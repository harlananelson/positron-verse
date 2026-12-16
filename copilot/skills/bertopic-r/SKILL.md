---
name: bertopic-r
description: "Design, implement, and verify BERTopic-style neural topic modeling in pure R (httr2/ollamar embeddings, uwot UMAP, dbscan HDBSCAN, tidytext c-TF-IDF, ellmer) or offline split Python+R stacks (bertopic + readr/tidyverse checks). Use when clustering free-text responses, enforcing document-level min_df privacy guards, fingerprinting chunked embeddings, separating sensitivity tiers, or verifying outlier and human-review governance."
---

# Neural Topic Modeling (BERTopic) in R & Python Skill

Comprehensive reference for **BERTopic-style neural topic modeling** (embeddings → UMAP → HDBSCAN → c-TF-IDF → human-reviewed topic labeling) with **two complete implementation paths**:
1. **Pure-R BERTopic pipeline** (zero Python / zero `reticulate` — idiomatic Posit R with `httr2`/`ollamar`, `uwot`, `dbscan`, `tidytext`, and optional `ellmer`)
2. **Offline Python fit + R verification** (pinned `bertopic` in Python with independent `tidyverse`/`readr` verification and downstream analysis)

---

## 1) Choosing the Right Stack

| Approach | Best When | Pros | Watch-Outs |
|---|---|---|---|
| **Pure-R BERTopic** (`httr2`/`ollamar` + `uwot` + `dbscan` + `tidytext` + `ellmer`) | Nix/Positron/Workbench R projects; `targets` + Quarto pipelines; want zero Python/PyTorch/`reticulate` friction | 100% tidyverse-native; no `libstdc++`/glibc or Python env drift; full control over `min_df` privacy guard | Must implement c-TF-IDF and topic merging explicitly; HDBSCAN in `dbscan` uses cluster `0` for noise (recode to `-1`) |
| **Split Python Fit + R Checks** (CLI Python `bertopic` + R `readr`/`dplyr`) | Want exact upstream `bertopic` features (`reduce_topics`, `SentenceTransformer`), strict offline Nix sandbox, process isolation | Zero `reticulate` ABI crashes; resumable chunked `.npy` embeddings; R independently verifies every output | Must enforce Python↔R row-index and whitespace parity (strip `[ \t\r\n]` only) |
| **CRAN `reticulate` Wrappers** (`bertopicr`, `BERTopic`) | Interactive R sessions where Python env is already stable | Convenient one-liner APIs, built-in BERTopic plots | Fragile across Nix/Positron/HPC Python ABIs; wrapper lag behind upstream `bertopic` |
| **Classical R Topic Models** (`stm`, `seededlda`) | Need covariate-adjusted topic prevalence inference without neural embeddings | Fast, pure R, formal statistical uncertainty (`stm`) | Bag-of-words only; misses semantic synonyms |

---

## 2) Pure-R BERTopic Pipeline (Zero Python)

Every stage of BERTopic maps cleanly to native R / Posit packages. Follow tidyverse invariants (`|>`, `<-`, `snake_case`, `here::here()`, `withr::with_seed()`).

### Packages

```r
library(tidyverse)
library(here)
library(httr2)
library(uwot)
library(dbscan)
library(tidytext)
library(jsonlite)
library(rlang)
library(withr)
```

### Stage 1: Prepare Documents & Stale-Embedding Fingerprint

Key every document to its 1-based `source_row` from `readr::read_csv(..., col_types = cols(.default = "c"))`. Strip only ASCII whitespace (`[ \t\r\n]`) so blank-row rules are explicit and reproducible.

```r
prep_documents <- function(path, text_col) {
  raw <- readr::read_csv(
    path,
    col_types = readr::cols(.default = readr::col_character()),
    show_col_types = FALSE
  )

  raw |>
    mutate(
      source_row = row_number(),
      text_raw = .data[[text_col]],
      text_clean = stringr::str_replace_all(
        coalesce(text_raw, ""),
        "^[ \\t\\r\\n]+|[ \\t\\r\\n]+$",
        ""
      )
    ) |>
    filter(nzchar(text_clean)) |>
    select(source_row, text = text_clean)
}

compute_input_fingerprint <- function(docs, source_path, text_col, model_name, chunk_size) {
  row_hashes <- purrr::map2_chr(
    docs$source_row,
    docs$text,
    \(r, t) rlang::hash(list(row = r, text = t))
  )
  list(
    source_file = basename(source_path),
    text_col = text_col,
    model = model_name,
    chunk_size = chunk_size,
    n_docs = nrow(docs),
    content_hash = rlang::hash(row_hashes)
  )
}
```

### Stage 2: Chunked Local Embeddings (Resumable + Guarded)

Call an approved local/internal embedding endpoint (for example, Ollama `bge-m3` on loopback `http://127.0.0.1:11434/api/embed`) in resumable chunks. Treat saved embeddings as **text-derived** (store only in a git-ignored restricted directory).

```r
embed_batch_ollama <- function(texts, model = "bge-m3", base_url = "http://127.0.0.1:11434") {
  resp <- httr2::request(paste0(base_url, "/api/embed")) |>
    httr2::req_body_json(list(model = model, input = unname(texts))) |>
    httr2::req_retry(max_tries = 3) |>
    httr2::req_perform() |>
    httr2::resp_body_json(simplifyVector = TRUE)

  as.matrix(resp$embeddings)
}

embed_documents_chunked <- function(
  docs,
  out_dir,
  fingerprint,
  model = "bge-m3",
  chunk_size = 500L,
  batch_size = 64L
) {
  dir.create(out_dir, recursive = TRUE, showWarnings = FALSE)
  state_path <- file.path(out_dir, "state.json")

  if (file.exists(state_path)) {
    saved <- jsonlite::read_json(state_path, simplifyVector = TRUE)
    if (!identical(saved$content_hash, fingerprint$content_hash) ||
        !identical(saved$model, fingerprint$model) ||
        !identical(as.integer(saved$chunk_size), as.integer(fingerprint$chunk_size))) {
      rlang::abort("Stale embeddings detected: state.json fingerprint does not match current input.")
    }
  } else {
    jsonlite::write_json(fingerprint, state_path, auto_unbox = TRUE, pretty = TRUE)
  }

  n <- nrow(docs)
  chunk_starts <- seq.int(1L, n, by = chunk_size)

  chunk_paths <- purrr::imap_chr(chunk_starts, \(start_i, idx) {
    end_i <- min(start_i + chunk_size - 1L, n)
    chunk_file <- file.path(out_dir, sprintf("emb_%04d.rds", idx))
    if (file.exists(chunk_file)) return(chunk_file)

    sub_texts <- docs$text[start_i:end_i]
    batches <- split(sub_texts, ceiling(seq_along(sub_texts) / batch_size))
    mat <- do.call(rbind, purrr::map(batches, \(b) embed_batch_ollama(b, model = model)))
    saveRDS(mat, chunk_file)
    chunk_file
  })

  do.call(rbind, purrr::map(chunk_paths, readRDS))
}
```

### Stage 3 & 4: UMAP Reduction + HDBSCAN Clustering

Match standard BERTopic defaults (`n_neighbors = 15`, `n_components = 5`, `min_dist = 0`, cosine UMAP; Euclidean HDBSCAN with `minPts = 30`). **Recode `dbscan::hdbscan()` cluster `0` to `-1`** so outlier semantics match BERTopic.

```r
fit_umap_hdbscan <- function(
  embeddings,
  seed = 42L,
  n_neighbors = 15L,
  n_components = 5L,
  min_cluster_size = 30L
) {
  reduced <- withr::with_seed(
    seed,
    uwot::umap(
      embeddings,
      n_neighbors = n_neighbors,
      n_components = n_components,
      min_dist = 0.0,
      metric = "cosine",
      n_threads = 1L
    )
  )

  cl <- dbscan::hdbscan(reduced, minPts = min_cluster_size)

  tibble(
    topic = if_else(cl$cluster == 0L, -1L, as.integer(cl$cluster)),
    prob = as.numeric(cl$membership_prob)
  )
}
```

### Stage 5: Document-Level `min_df` Guard + Class-Based TF-IDF (c-TF-IDF)

**Critical privacy and quality rule:** Filter unigrams and bigrams on **distinct document frequency (`min_doc_freq >= 10`) BEFORE aggregating to topics**, so rare terms or personal names can never appear in topic labels.

```r
compute_ctfidfs <- function(docs, assignments, min_doc_freq = 10L, top_n = 10L) {
  df <- bind_cols(docs, assignments)

  # Tokenize unigrams + bigrams on raw documents
  unigrams <- df |>
    tidytext::unnest_tokens(term, text, token = "words") |>
    anti_join(tidytext::stop_words, by = c("term" = "word")) |>
    filter(!stringr::str_detect(term, "^[0-9]+$"))

  bigrams <- df |>
    tidytext::unnest_tokens(term, text, token = "ngrams", n = 2L) |>
    filter(!is.na(term)) |>
    separate_wider_delim(term, delim = " ", names = c("w1", "w2"), cols_remove = FALSE) |>
    filter(!w1 %in% tidytext::stop_words$word, !w2 %in% tidytext::stop_words$word) |>
    select(-w1, -w2)

  tokens <- bind_rows(unigrams, bigrams)

  # Privacy & quality guard: term must appear in >= min_doc_freq distinct documents
  allowed_vocab <- tokens |>
    distinct(source_row, term) |>
    count(term, name = "doc_freq") |>
    filter(doc_freq >= min_doc_freq) |>
    select(term)

  # Class-based TF-IDF across non-outlier topics (topic != -1)
  topic_terms <- tokens |>
    semi_join(allowed_vocab, by = "term") |>
    filter(topic != -1L) |>
    count(topic, term, name = "tf")

  avg_words_per_topic <- topic_terms |>
    summarise(n_words = sum(tf), .by = topic) |>
    summarise(avg = mean(n_words)) |>
    pull(avg)

  term_totals <- topic_terms |>
    summarise(total_tf = sum(tf), .by = term)

  topic_terms |>
    left_join(term_totals, by = "term") |>
    mutate(
      idf = log(1 + avg_words_per_topic / total_tf),
      c_tf_idf = tf * idf
    ) |>
    slice_max(c_tf_idf, n = top_n, with_ties = FALSE, by = topic) |>
    arrange(topic, desc(c_tf_idf))
}
```

### Stage 6 (Optional): Topic-Cap Merging & `ellmer` Label Proposals

- **Merging excess topics in pure R:** Compute each non-outlier topic's centroid embedding (`colMeans`), compute cosine similarity between topic centroids, and iteratively merge the smallest topics into their closest neighbor above a threshold (or use `hclust(as.dist(1 - cos_sim), method = "average")` + `cutree(k = max_topics)`), then recompute c-TF-IDF on the merged topics. Record that merged rows have `prob = NA_real_`.
- **LLM label proposals (`ellmer`):** Pass **only** the `min_doc_freq`-filtered c-TF-IDF terms and up to 3 truncated representative examples (≤300 chars) to an approved endpoint via `ellmer::chat_openai()` / `ellmer::chat_ollama()`. Require concise labels (≤60 chars, no quotes, no proper names) and treat every label as a **proposal** until human sign-off.

---

## 3) Split Python Fit + R Verification Pattern (Offline / Sandboxed)

When using upstream Python `bertopic` (`0.17+`) in an offline, sandboxed, or Nix-managed environment, keep Python strictly on the fit step and let **R own verification and downstream analysis**.

### Offline Nix / Sandbox Environment
- Pin every Python wheel (`bertopic`, `sentence-transformers`, `umap-learn`, `hdbscan`, `scikit-learn`, CPU `torch`) and pin the embedding model revision (e.g. `sentence-transformers/all-MiniLM-L6-v2`) with per-file `sha256` hashes in the Nix store.
- Export in the launcher wrapper:
  - `HF_HUB_OFFLINE=1`
  - `TRANSFORMERS_OFFLINE=1`
  - `TOKENIZERS_PARALLELISM=false`
  - `NUMBA_CACHE_DIR=/tmp/numba-cache` and `MPLCONFIGDIR=/tmp/mpl` — **required** on Nix because UMAP's `numba` tries to write compiled caches next to read-only store files.

### Resumable 3-Stage CLI Architecture
Split the script into three idempotent subcommands so every step fits within sandbox time limits and leaves explicit artifacts on disk:
1. **`probe`**: Verify all imports (report *every* missing package at once), load the local model, verify input file/column, and confirm every output directory is writable.
2. **`embed`**: Embed in chunks (e.g. 5,000 rows per `.npy`), skipping existing chunks, stopping cleanly before any time budget expires. Write `state.json` with a fingerprint (`source`, `column`, `chunk_size`, `row_count`, `answer_count`, and `sha256` over every `(source_row, text)` pair). Refuse to append or fit if the fingerprint mismatches — preventing silent reuse of stale embeddings.
3. **`fit`**: Load saved `.npy` chunks, run UMAP + HDBSCAN + c-TF-IDF, and write tiered outputs.

### Reference Python Settings & Pitfalls

```python
from sklearn.feature_extraction.text import CountVectorizer
from umap import UMAP
from hdbscan import HDBSCAN
from bertopic import BERTopic

# CRITICAL: build vocabulary on raw documents (min_df counts documents, not topics)
doc_vec = CountVectorizer(ngram_range=(1, 2), stop_words="english", binary=True, min_df=10)
doc_vec.fit(documents)
fixed_vocab = doc_vec.vocabulary_

topic_vec = CountVectorizer(ngram_range=(1, 2), stop_words="english", vocabulary=fixed_vocab)

umap_model = UMAP(
    n_neighbors=15, n_components=5, min_dist=0.0, metric="cosine", random_state=seed
)
hdbscan_model = HDBSCAN(
    min_cluster_size=30, metric="euclidean", cluster_selection_method="eom", prediction_data=True
)

topic_model = BERTopic(
    umap_model=umap_model,
    hdbscan_model=hdbscan_model,
    vectorizer_model=topic_vec,
    calculate_probabilities=False,  # keeps memory bounded
)
topics, probs = topic_model.fit_transform(documents, embeddings=embeddings)

# Cap topics if HDBSCAN over-segments; nr_topics INCLUDES outlier topic -1
max_topics = 40
n_non_outlier = len({t for t in topics if t != -1})
if n_non_outlier > max_topics:
    topic_model.reduce_topics(documents, nr_topics=max_topics + 1)
    # Note: reduce_topics can drop per-document probabilities -> record NaN explicitly
```

### Python ↔ R Row & Whitespace Parity Pitfall
- Python's default `str.strip()` removes Unicode non-breaking spaces (`\u00a0`), whereas R's `trimws()` does **not**.
- Strip only `" \t\r\n"` in both Python (`s.strip(" \t\r\n")`) and R (`stringr::str_replace_all(s, "^[ \\t\\r\\n]+|[ \\t\\r\\n]+$", "")`) so both languages agree on which rows are blank and produce identical 1-based `source_row` keys matching `readr::read_csv(..., col_types = cols(.default = "c"))` (including multi-line quoted CSV fields).

---

## 4) Sensitivity-Tier Output Separation

Separate artifacts by data sensitivity from the start — never dump raw text, embeddings, and shareable summary counts into one directory:

| Tier | Files | Contains Text? | Git / Sharing Rule |
|---|---|---|---|
| **1. Aggregates & provenance** | `topic_sizes.csv` (`topic, n`), `run.json` (settings, seed, package versions, counts, outlier share, timings) | No | Safe to commit & share |
| **2. Row-keyed assignments** | `doc_topics.csv` (`source_row, topic, prob`) | No | Internal join key for R (`readr`) |
| **3. Text-derived (restricted)** | `topic_terms.csv`, `topic_examples.csv` (≤3 examples, truncated ≤300 chars), saved **embeddings** (`.rds` / `.npy`) | Yes (embeddings are text-derived!) | Git-ignored, restricted access |

---

## 5) Independent R Verification Checklist

Never treat exit code `0` as proof of correctness. Run an independent R check script against the source data after every fit:

```r
verify_topic_outputs <- function(source_path, text_col, assignments_path, sizes_path, run_json_path) {
  docs <- prep_documents(source_path, text_col)
  assign_df <- readr::read_csv(assignments_path, show_col_types = FALSE)
  sizes_df <- readr::read_csv(sizes_path, show_col_types = FALSE)
  meta <- jsonlite::read_json(run_json_path, simplifyVector = TRUE)

  stopifnot(
    "Row count mismatch vs non-blank source rows" = nrow(assign_df) == nrow(docs),
    "source_row mismatch vs readr 1-based rows" = identical(assign_df$source_row, docs$source_row),
    "Topic sizes do not sum to assigned rows" = sum(sizes_df$n) == nrow(assign_df),
    "Outlier share mismatch" = abs(mean(assign_df$topic == -1L) - meta$outlier_share) < 1e-6
  )

  recomputed <- assign_df |> count(topic, name = "n") |> arrange(topic)
  expected <- sizes_df |> arrange(topic)
  stopifnot("topic_sizes.csv disagrees with doc_topics.csv" = identical(recomputed, expected))

  invisible(TRUE)
}
```

Also verify reproducibility (same seed produces identical clusters on synthetic test data) and confirm subgroup/time tables rebuild identically from `doc_topics.csv`.

---

## 6) Outliers, Governance & Analytic Caveats

Always enforce and report these four rules in every topic-modeling analysis:

1. **Keep outlier topic `-1` visible:** Report both the outlier count and outlier share explicitly. Do **not** run `reduce_outliers()` by default — reassigning noise documents is an analytic decision a human must justify, not an automatic post-processing step.
2. **Account for `-1` when capping topics:** `reduce_topics(nr_topics = K + 1)` counts topic `-1` toward the cap, and merging may clear per-document probabilities (`NaN` / `NA_real_`).
3. **Human-in-the-loop labels & taxonomy mapping:** LLM-generated labels (≤60 chars, no quotes/names) and taxonomy actions (`map`, `split`, `new`, `reject`, `outlier`) remain **proposals** until a human reviews and approves them. Never link unreviewed machine topics to outcome metrics or scores. Cross-tabulate clusters against a human-coded validation sample whenever available.
4. **Always state two structural limits in reports:**
   - Single-topic assignment misses documents that discuss **multiple subjects**.
   - Embedding clusters group by **semantic subject**, not sentiment — a single topic can mix praise and complaint.

---

## 7) Key References

- **BERTopic documentation:** https://maartengr.github.io/BERTopic/
- **Text Mining with R (Silge & Robinson):** https://www.tidytextmining.com/
- **`uwot` (UMAP in R):** https://jlmelville.github.io/uwot/
- **`dbscan` (HDBSCAN in R):** https://cran.r-project.org/package=dbscan
- **`ellmer` (Posit LLM interface for R):** https://ellmer.tidyverse.org/
- **`bertopicr` (CRAN R wrapper):** https://cran.r-project.org/package=bertopicr
- **`stm` (Structural Topic Models):** https://www.structuraltopicmodel.com/
