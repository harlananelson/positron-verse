---
name: r-performance
description: "Profile, benchmark, and optimize R code using bench, profvis, lobstr, vectorization, mirai parallelism, and large-data backends (dplyr, dtplyr/data.table, duckplyr/duckdb, arrow, polars). Use when diagnosing slow R pipelines, memory bottlenecks, or choosing the right tabular compute engine."
---

# Performance & Profiling Skill

Comprehensive reference for measuring and improving R code performance. Based on *Advanced R (2e)* Chapters 23-24 (Measuring performance, Improving performance), the [bench package](https://bench.r-lib.org/), [profvis](https://rstudio.github.io/profvis/), and current Posit benchmarks.

---

## 1) The Performance Workflow

```
1. Make it correct      ← prove the code does the right thing first
2. Make it tested       ← lock the behavior with tests
3. Measure              ← profvis / bench::mark — find the bottleneck
4. Form a hypothesis    ← which line is slow, why
5. Try one change       ← change one thing
6. Measure again        ← did the change help? did it break anything?
7. Stop when fast enough
```

**Don't optimize blind.** Two violations to refuse:

- "This loop is probably slow, let me rewrite it." → measure first.
- "This *might* be a hot spot." → profvis tells you which line. Trust it.

The expensive thing is rarely where you think it is. R's most common bottleneck is `data.frame`/`tibble` row growth in a loop, which profvis spots immediately and which "loop is slow" rewrites do not always catch.

---

## 2) profvis — Visual Profiling

The first tool to reach for. Wraps an expression, runs it, and produces an interactive flamegraph showing which calls accumulated time and memory.

```r
library(profvis)

profvis({
  data <- read_csv("big.csv")
  result <- data |>
    mutate(z = (x - mean(x)) / sd(x), .by = group) |>
    filter(z > 2) |>
    summarize(n = n(), .by = group)
  arrange(result, desc(n))
})
```

The output opens in a browser tab (or RStudio/Positron pane). Two panels:

- **Top:** flamegraph — call stack depth × time
- **Bottom:** annotated source — time + memory per line

### Reading the output

| What you see | What to do |
|---|---|
| One function dominates total time | Optimize that function |
| Many small calls add up (e.g., `<GC>` heavy) | Memory pressure — preallocate or move to a copy-light backend |
| Wide stack with no single bottleneck | Either you're already fast, or the algorithm itself is the issue |
| `.Call` or `<Anonymous>` dominates | Often a vectorization opportunity hidden inside a loop |

### Common idioms to recognize

- **`<GC>` 30–60% of runtime** → growing object in a loop, or copy-on-modify storm. Preallocate.
- **`paste`/`paste0` heavy** → use `glue::glue()` or `stringi::stri_c()` for repeated concatenation.
- **`rbind` heavy** → replace with `purrr::list_rbind()` or `vctrs::vec_rbind()` outside the loop.

---

## 3) bench::mark() — Modern Microbenchmarking

For comparing two or more candidate implementations of the same operation. Tracks median time, GC, allocations, and verifies the candidates produce the same result.

```r
library(bench)

x <- runif(1e6)

bench::mark(
  base       = sum(x) / length(x),
  mean_fn    = mean(x),
  manual     = Reduce("+", x) / length(x),
  iterations = 50L
)
```

Output columns to read first:

| Column | What it means |
|---|---|
| `min` | Fastest single iteration — best-case |
| `median` | Typical iteration — what you'll see in practice |
| `itr/sec` | Throughput — useful when comparing across orders of magnitude |
| `mem_alloc` | Total allocations — proxy for GC pressure |
| `gc/sec` | GC events — non-zero usually explains "but my microbench says it's fast?" disappointment in real use |

### Running across input sizes

```r
press_results <- bench::press(
  n = 10 ^ (3:6),
  {
    x <- runif(n)
    bench::mark(
      base    = sum(x) / length(x),
      mean_fn = mean(x),
      iterations = 30L
    )
  }
)

autoplot(press_results)   # ggplot of time vs n, by candidate
```

### The `check =` argument

By default `bench::mark()` requires every candidate to return `identical()` results. Disable only when you know the difference is acceptable (e.g., `data.table` vs `dplyr` on the same query may differ in row order).

```r
bench::mark(..., check = FALSE)
```

Better: use `bench::mark(..., relative = TRUE)` and add an explicit equivalence test.

---

## 4) microbenchmark — Older Alternative

Still very common in published benchmarks. Use `bench::mark()` for new code. `microbenchmark` reports nanoseconds and runs more iterations by default but doesn't track memory.

```r
library(microbenchmark)
microbenchmark(
  base    = sum(x) / length(x),
  mean_fn = mean(x),
  times   = 1000L
)
```

If you have a choice, prefer `bench::mark()`.

---

## 5) Memory Profiling

### `lobstr::mem_used()` — current R memory footprint

```r
library(lobstr)
mem_used()
```

### `lobstr::obj_size()` — size of one or more objects

```r
obj_size(mtcars)
obj_size(mtcars, iris)         # combined, accounting for shared structure
```

`obj_size` accounts for shared structure that `object.size` misses — important when large objects share underlying data via copy-on-modify.

### `profmem::profmem()` — allocation log

For finding *where* allocations come from rather than just total memory:

```r
library(profmem)
p <- profmem({
  x <- numeric(1e6)
  for (i in seq_along(x)) x[i] <- i^2
})
p
```

Lists every allocation with size and call site. Useful for nailing down growing-object loops.

### `lobstr::ast()` — visualize call structure

```r
ast(f(g(x), h(y)))
```

Less about performance, more about understanding what an expression is doing. Helps when reading other people's tidy-eval code.

---

## 6) Vectorization — Concrete Patterns

Vectorization is "let R's underlying C loop do the work" and is the single biggest performance lever in pure-R code.

### Replace explicit loops with vectorized operations

```r
# Slow — explicit element-wise
result <- numeric(length(x))
for (i in seq_along(x)) result[i] <- x[i]^2 + y[i]
# ~ 100x slower than:
result <- x^2 + y
```

### Replace `if`/`else` chains with `if_else()` or `case_when()`

```r
# Slow — element-wise branching
out <- character(length(x))
for (i in seq_along(x)) out[i] <- if (x[i] > 0) "pos" else "neg"

# Vectorized
out <- if_else(x > 0, "pos", "neg")
```

### Preallocate when growth is unavoidable

```r
# Catastrophic — quadratic time, lots of GC
results <- list()
for (i in seq_len(n)) results[[length(results) + 1]] <- f(i)

# Preallocate — linear time
results <- vector("list", n)
for (i in seq_len(n)) results[[i]] <- f(i)

# Best — declarative, no manual indexing
results <- map(seq_len(n), f)
```

### Replace `apply` over matrix rows with `rowSums`/`colSums`/`matrixStats`

```r
apply(m, 1, sum)              # ~10× slower
rowSums(m)                    # vectorized
matrixStats::rowQuantiles(m)  # for less-common reductions
```

### `data.frame` row growth in a loop

The single most common R performance bug. Use `purrr::list_rbind()` after the loop, or `dplyr::bind_rows()`:

```r
# Slow — quadratic, many copies
out <- tibble()
for (i in seq_len(n)) out <- bind_rows(out, run(i))

# Fast — collect then bind once
results <- map(seq_len(n), run)
out <- list_rbind(results)
```

---

## 7) When to Switch Tools

Pure dplyr is the right default. Consider switching when:

| Situation | Reach for | Why |
|---|---|---|
| Dataset > ~10M rows, aggregation/join is the bottleneck | `data.table` + `collapse` | 5–20× faster on large group-by per Posit blog 2025 |
| In-place column update on very large data | `data.table` | dplyr always copies; data.table modifies by reference |
| File-based or columnar data exceeds RAM | `arrow` | Lazy, predicate pushdown, larger-than-memory |
| Mixed SQL + ETL, single-machine OLAP | `duckdb` | Full SQL, larger-than-memory, very fast joins; access via `duckdb::dbConnect()` or `duckplyr` |
| dplyr-style API on huge data | `polars` (R bindings) or `duckplyr` | Newer, fast, opinionated |
| Database-backed analysis | `dbplyr` | dplyr verbs translated to SQL, lazy evaluation |
| GPU-accessible data | `arrow` + `cudf` (Python interop) | Niche; usually worth more in Python |

**Rule:** measure before switching. Switching tools is a non-trivial rewrite; the cost-benefit only justifies for sustained pipelines where you'll run it many times.

---

## 8) Parallelism — `mirai` is the Modern Story

The R parallel landscape has churned. Current state (2026):

| Package | Status | Use it for |
|---|---|---|
| **`mirai`** | Active, recommended | New code — fast, lightweight async + parallel |
| `furrr` | Active | Drop-in `purrr` replacement; stable but `mirai` direct is now preferred for new work |
| `future` | Active, in maintenance mode | Backend that `furrr` builds on; still fine for existing code |
| `parallel` (base R) | Stable | OS-portable basics; less ergonomic than mirai |
| `foreach` + `doParallel` | Legacy | Don't reach for in new code |

### `mirai` minimal pattern

```r
library(mirai)
daemons(4)                                # spin up 4 workers
m <- mirai({ Sys.sleep(1); 1 + 1 }, ...)  # async; returns immediately
m[]                                       # block and collect → 2
daemons(0)                                # tear down
```

### Parallel `map` with `mirai_map`

```r
results <- mirai_map(
  1:100,
  \(i) heavy_computation(i)
)[]
```

### Parallel `purrr` via `furrr` (still supported)

```r
library(furrr)
plan(multisession, workers = 4)
results <- future_map(1:100, heavy_computation)
plan(sequential)   # always tear down
```

For new code, prefer `mirai_map`. For existing `furrr` code, no rush to migrate.

---

## 9) Performance Anti-Patterns

| Anti-pattern | Fix |
|---|---|
| `for` with `c()`/`rbind()`/`paste0()` accumulation | Preallocate, or `map()` + `list_rbind()`/`list_c()` |
| `apply(df, 1, ...)` on a data frame | `pmap()` or `rowwise()` + `mutate()` (or matrixStats if numeric) |
| `do.call(rbind, list_of_dfs)` | `list_rbind()` |
| `df$col <- df$col * 2` in a loop | `mutate(col = col * 2)` once outside the loop |
| `for (i in 1:nrow(df))` mutating `df[i, ]` | Vectorize the operation |
| Repeated string concatenation | `glue::glue_collapse()` or `stringi::stri_c()` |
| `unique()` followed by `sort()` followed by `length()` | `n_distinct()` |
| Nested `mutate()` calls each with full table copy | Single `mutate()` with multiple expressions |
| `ifelse()` on character vectors (loses attributes) | `dplyr::if_else()` |

---

## 10) When Optimization Should Stop

The simplest test for "fast enough":

1. Is the function on a hot path (many calls per session)? If no, stop.
2. Is the typical runtime > 5% of total session time? If no, stop.
3. Can the optimization be expressed in one obvious change? If yes, do it. If no, you're entering custom-Rcpp / GPU territory and the cost of complexity exceeds the benefit unless you're maintaining a package.

Code that is clear and 30% slower beats code that is clever and 5× faster but unreadable. Profile, fix the worst, move on.

---

## 11) Key References

- **profvis**: https://rstudio.github.io/profvis/
- **bench package**: https://bench.r-lib.org/
- **lobstr (memory inspection)**: https://lobstr.r-lib.org/
- **profmem**: https://cran.r-project.org/package=profmem
- **mirai**: https://shikokuchuo.net/mirai/
- **Advanced R — Measuring performance**: https://adv-r.hadley.nz/perf-measure.html
- **Advanced R — Improving performance**: https://adv-r.hadley.nz/perf-improve.html
- **Posit blog — dplyr vs data.table 2025**: https://posit.co/blog/ (search dplyr-vs-data-table)
- **arrow R package**: https://arrow.apache.org/docs/r/
- **duckdb R package**: https://duckdb.org/docs/api/r
- **duckplyr**: https://duckdblabs.github.io/duckplyr/
