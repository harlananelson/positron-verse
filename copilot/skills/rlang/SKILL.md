---
name: rlang
description: "Write R functions using tidy evaluation (rlang) that accept unquoted dplyr/tidyr column names, tidy-select expressions, and forwarded dots. Use when embracing arguments with {{ }}, injecting with !! and :=, using .data/.env pronouns, handling across() and pick(), or debugging data-masking errors."
---

# Tidy Evaluation (rlang) Skill

Comprehensive reference for tidy evaluation in dplyr/tidyr-style functions. Based on the [rlang programming vignette](https://rlang.r-lib.org/reference/topic-data-mask.html), the [dplyr programming vignette](https://dplyr.tidyverse.org/articles/programming.html), and *Advanced R (2e)* Chapters 19-20.

---

## 1) Why Tidy Eval Exists

Tidyverse functions use **data masking**: column names referenced unquoted as if they were variables in the calling scope. That's what lets you write:

```r
mtcars |> filter(cyl == 6, hp > 150)
```

instead of

```r
mtcars[mtcars$cyl == 6 & mtcars$hp > 150, ]
```

When you write a function that *wraps* a tidyverse call, you have to forward unquoted column names without R evaluating them in the wrong scope. That's what `{{ }}` and friends are for.

### The Three Tasks

| Task | Tool | Example |
|---|---|---|
| Pass one column name in | `{{ var }}` | `mean({{ col }}, na.rm = TRUE)` |
| Pass many column names in | `...` + `pick()` / `across()` | `summarize(across(c(...), mean))` |
| Build a name dynamically | `:=` + `englue()` | `mutate("{{ var }}_z" := ...)` |

Most everyday wrapper functions only need the first two. `enquo()` + `!!` is the older API that's still used in cases where `{{ }}` doesn't reach.

---

## 2) Single-Argument Embracing — `{{ var }}`

The modern default. Inside a function body, `{{ x }}` means "the expression the caller passed for `x`."

```r
mean_of <- function(data, var) {
  data |>
    summarize(mean = mean({{ var }}, na.rm = TRUE))
}

mtcars |> mean_of(mpg)         # works
mtcars |> mean_of(hp + disp)   # also works — expressions, not just names
```

### Embracing in `.by` and group keys

```r
mean_by <- function(data, var, group) {
  data |>
    summarize(mean = mean({{ var }}, na.rm = TRUE), .by = {{ group }})
}

mtcars |> mean_by(mpg, cyl)
```

### Embracing in `aes()` (ggplot2)

```r
plot_xy <- function(data, x, y) {
  ggplot(data, aes(x = {{ x }}, y = {{ y }})) +
    geom_point()
}

mtcars |> plot_xy(wt, mpg)
```

### When `{{ }}` doesn't reach

Inside `if`, `print()`, `paste()`, or any non-data-masking context, `{{ }}` produces a quosure object that gets printed weirdly. Use `as_label()` or `as_name()`:

```r
report <- function(data, var) {
  cli::cli_inform("Summarizing {.field {rlang::as_label(rlang::enquo(var))}}")
  data |> summarize(mean = mean({{ var }}, na.rm = TRUE))
}
```

For a column-name string, use `englue()` (see §6).

---

## 3) Forwarding `...`

When the caller may pass multiple column names, take `...` and forward unmodified. Inside dplyr verbs, `...` works directly:

```r
group_summary <- function(data, ..., var) {
  data |>
    summarize(mean = mean({{ var }}, na.rm = TRUE), .by = c(...))
}

mtcars |> group_summary(cyl, gear, var = mpg)
```

For `across()` over caller-supplied columns:

```r
zscore_cols <- function(data, ...) {
  data |>
    mutate(across(c(...), \(x) (x - mean(x, na.rm = TRUE)) / sd(x, na.rm = TRUE)))
}

mtcars |> zscore_cols(mpg, hp, wt)
```

For tidyselect helpers passed through:

```r
zscore_where <- function(data, .where = where(is.numeric)) {
  data |>
    mutate(across({{ .where }}, \(x) (x - mean(x)) / sd(x)))
}

mtcars |> zscore_where(starts_with("d"))
```

---

## 4) Dynamic Names with `:=` and `englue()`

To name a new column based on its input column:

```r
center <- function(data, var) {
  data |>
    mutate("{{ var }}_centered" := {{ var }} - mean({{ var }}, na.rm = TRUE))
}

mtcars |> center(mpg)   # adds mpg_centered
```

The `"name"` syntax does string interpolation via `englue()`. The walrus operator `:=` is required because R syntax doesn't allow expressions on the LHS of `=`.

### Multiple inputs in the name

```r
delta <- function(data, a, b) {
  data |>
    mutate("{{ a }}_minus_{{ b }}" := {{ a }} - {{ b }})
}

mtcars |> delta(hp, disp)   # adds hp_minus_disp
```

### Conditional naming

```r
maybe_z <- function(data, var, suffix = NULL) {
  newname <- if (is.null(suffix)) "{{ var }}_z" else "{{ var }}_{suffix}"
  data |> mutate({{ newname }} := scale({{ var }})[, 1])
}
```

---

## 5) Tidyselect Helpers

`across()`, `pick()`, `select()`, and `pivot_longer(cols = )` all accept tidyselect expressions:

```r
all_of(c("mpg", "hp"))      # exact names — error if any missing
any_of(c("mpg", "missing")) # exact names — silent if any missing
where(is.numeric)           # predicate over column types
starts_with("score")        # name pattern
ends_with("_pct")
contains("date")
matches("^x\\d+$")          # regex
last_col()
everything()
```

When forwarding caller selections, use `all_of()` to convert character vectors:

```r
summarize_cols <- function(data, cols) {
  data |> summarize(across(all_of(cols), mean, na.rm = TRUE))
}

summarize_cols(mtcars, c("mpg", "hp"))
```

Without `all_of()`, dplyr will warn loudly about ambiguity between external and column names.

---

## 6) `enquo()` + `!!` — When You Need It

`{{ }}` is sugar for `!!enquo()`. They're equivalent for simple cases, but the explicit form lets you inspect or transform the captured expression.

```r
my_summary <- function(data, var) {
  q <- rlang::enquo(var)            # capture without evaluating
  msg <- rlang::as_label(q)         # for messages / column names
  cli::cli_inform("Summarizing {msg}")
  data |> summarize(mean = mean(!!q, na.rm = TRUE))
}
```

### Multiple captures with `enquos()`

```r
my_summary <- function(data, ...) {
  qs <- rlang::enquos(..., .named = TRUE)
  data |> summarize(!!!purrr::map(qs, \(q) expr(mean(!!q, na.rm = TRUE))))
}
```

### When to reach for the old API

- You need to inspect or modify a captured expression
- You need to splice a list of expressions with `!!!`
- You're writing rlang infrastructure

Otherwise, prefer `{{ }}` and `...`.

---

## 7) Common Pitfalls

### Forgetting to embrace inside helpers

```r
# Wrong — `var` is treated as a column literally named "var"
sum_helper <- function(data, var) {
  data |> summarize(total = sum(var))
}

# Right
sum_helper <- function(data, var) {
  data |> summarize(total = sum({{ var }}))
}
```

### Embracing in non-data-masking contexts

```r
# Wrong — paste() is not data-masking
title_for <- function(var) {
  paste("Distribution of", {{ var }})  # prints quosure, not the name
}

# Right
title_for <- function(var) {
  paste("Distribution of", rlang::as_label(rlang::enquo(var)))
}
```

### Using `enquo()` on `...`

`enquo()` works on a single argument; for `...`, use `enquos()` or just pass `...` straight through to dplyr verbs.

### Name collisions between data and external variables

```r
threshold <- 10
filter_above <- function(data, threshold) {
  data |> filter(value > threshold)   # which threshold? data column or argument?
}
```

Use `.data$value` or `.env$threshold` to disambiguate when the function takes an argument with the same name as a column:

```r
filter_above <- function(data, threshold) {
  data |> filter(.data$value > .env$threshold)
}
```

The `.data` and `.env` pronouns are in rlang and are the recommended fix.

### Forgetting `all_of()` with character vectors

```r
# Warns: "Using an external vector in selections..."
summarize_cols <- function(data, cols) {
  data |> summarize(across(cols, mean))
}

# Clean
summarize_cols <- function(data, cols) {
  data |> summarize(across(all_of(cols), mean))
}
```

---

## 8) Decision Table: Which Tool

| Situation | Use |
|---|---|
| Pass one unquoted column to a wrapper | `{{ var }}` |
| Pass many unquoted columns | `...` then `c(...)` or `pick(...)` |
| Caller-supplied tidyselect expression | `{{ .selector }}` parameter |
| Caller-supplied character vector of names | `all_of(cols)` |
| Build a column name from input names | `"{{ a }}_{{ b }}" := ...` |
| Build a column name from strings | `"{var}_z" :=` (via glue) or `"{newname}" :=` |
| Inspect / transform a captured expression | `q <- enquo(var)` then `as_label(q)`, `expr_text(q)` |
| Splice a list of captured expressions | `!!!enquos(...)` |
| Disambiguate column from variable | `.data$col` and `.env$var` |
| Print a column name in a message | `as_label(enquo(var))` or `englue("{{ var }}")` |

---

## 9) Working Inside dplyr-Calling Functions vs Standalone Helpers

If your function is a thin wrapper around a single dplyr verb, embrace once:

```r
top_n_by <- function(data, n, var) {
  data |> slice_max(order_by = {{ var }}, n = n)
}
```

If your function chains multiple verbs and the same column is used in several, embrace inside each:

```r
center_and_scale <- function(data, var) {
  data |>
    mutate(
      "{{ var }}_centered" := {{ var }} - mean({{ var }}, na.rm = TRUE),
      "{{ var }}_z" := ({{ var }} - mean({{ var }}, na.rm = TRUE)) /
                       sd({{ var }}, na.rm = TRUE)
    )
}
```

If the embracing gets repetitive, capture once with `enquo()` and splice with `!!`:

```r
center_and_scale <- function(data, var) {
  q <- rlang::enquo(var)
  data |>
    mutate(
      "{{ var }}_centered" := !!q - mean(!!q, na.rm = TRUE),
      "{{ var }}_z" := (!!q - mean(!!q, na.rm = TRUE)) /
                       sd(!!q, na.rm = TRUE)
    )
}
```

---

## 10) Testing Tidy-Eval Functions

Always test that your wrapper handles:

1. A bare column name (`mpg`)
2. An expression (`mpg / 1000`)
3. A name passed via a variable (`var <- sym("mpg"); f(data, !!var)`)
4. A column-name string forwarded through `all_of()`

```r
test_that("mean_of works with bare names, expressions, and forwarded selections", {
  expect_equal(mean_of(mtcars, mpg)$mean, mean(mtcars$mpg))
  expect_equal(mean_of(mtcars, mpg / 2)$mean, mean(mtcars$mpg / 2))

  result_via_select <- mtcars |> select(all_of("mpg")) |> summarize(mean = mean(mpg))
  expect_equal(mean_of(mtcars, mpg)$mean, result_via_select$mean)
})
```

`testthat::expect_error()` patterns specific to tidy eval failures:

```r
expect_error(mean_of(mtcars, missing_col), "object .* not found")
expect_error(mean_of(mtcars, mpg, mpg), "unused argument")
```

---

## 11) Key References

- **dplyr programming vignette**: https://dplyr.tidyverse.org/articles/programming.html
- **rlang data-mask reference**: https://rlang.r-lib.org/reference/topic-data-mask.html
- **rlang `{{ }}` reference**: https://rlang.r-lib.org/reference/embrace-operator.html
- **rlang `:=` and `englue()`**: https://rlang.r-lib.org/reference/glue-operators.html
- **Advanced R Ch. 19 — Quasiquotation**: https://adv-r.hadley.nz/quasiquotation.html
- **Advanced R Ch. 20 — Evaluation**: https://adv-r.hadley.nz/evaluation.html
- **`.data` and `.env` pronouns**: https://rlang.r-lib.org/reference/dot-data.html
