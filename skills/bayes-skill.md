# Bayesian Modeling Skill

> **Usage:** Load this file into Claude Code (via CLAUDE.md pointer) or paste into an LLM session for fitting Bayesian models with `brms` or `rstanarm`, summarizing posteriors with `posterior` and `tidybayes`, and diagnosing MCMC convergence.

Comprehensive reference for Bayesian probabilistic modeling in R. Covers `brms`, `rstanarm`, `posterior`, `tidybayes`, `bayesplot`, `loo`. Based on [Statistical Rethinking 2e](https://xcelab.net/rm/statistical-rethinking/) (McElreath), the [brms documentation](https://paul-buerkner.github.io/brms/), and the [tidybayes vignettes](https://mjskay.github.io/tidybayes/).

This skill is about **Bayesian inference** — estimating parameter posteriors. It is *not* about Bayesian *optimization* for hyperparameter tuning, which lives in `tidymodels-skill.md` (`tune_bayes()`).

---

## 1) When Bayesian Is the Right Tool

| Situation | Bayesian | Frequentist |
|---|---|---|
| Need a probability statement about parameters | ✓ | ✗ (CIs are about repeated sampling) |
| Strong prior information from domain or prior studies | ✓ | ✗ (no formal mechanism) |
| Small sample size where MLE is unstable | ✓ | risky |
| Need to propagate uncertainty through downstream calcs | ✓ (posterior draws) | indirect |
| Hierarchical models with partial pooling | ✓ (cleaner; lme4 also fine) | ✓ (lme4 is fast) |
| Decision-theoretic loss minimization | ✓ | hard |
| Hard runtime budget (millions of rows, sub-second fit) | ✗ | ✓ |
| Audience expects p-values | ✗ | ✓ |

The runtime cost is real: a 1000-row regression that fits in milliseconds with `lm()` takes 30–120 seconds with `brm()` because Stan compiles the model and runs MCMC. For the problems Bayesian inference solves, this trade is worth it. For "I want a regression coefficient," it is not.

---

## 2) brms — Formula-Driven Workflow

`brms` (Bayesian Regression Models using Stan) takes lme4-style formulas and fits them with Stan. The most common Bayesian R workflow.

```r
library(brms)

fit <- brm(
  mpg ~ wt + (1 | cyl),
  data    = mtcars,
  family  = gaussian(),
  prior   = c(
    prior(normal(0, 5), class = "b"),       # slope
    prior(normal(20, 10), class = "Intercept"),
    prior(exponential(1), class = "sigma")
  ),
  chains  = 4,
  iter    = 2000,
  warmup  = 1000,
  cores   = 4,
  seed    = 1,
  refresh = 100,
  backend = "cmdstanr"   # faster compile + safer than rstan
)

summary(fit)
```

### Common families

| Family | Use for |
|---|---|
| `gaussian()` | Continuous outcome, unbounded |
| `student()` | Continuous outcome with heavy tails / outliers |
| `bernoulli()` | Binary outcome |
| `binomial()` | Counts of successes / trials |
| `poisson()` | Counts |
| `negbinomial()` | Counts with overdispersion |
| `cumulative()` | Ordinal outcome |
| `beta()` | Proportions in (0, 1) |
| `lognormal()` | Positive-valued continuous |
| `weibull()` / `cox()` | Time-to-event |
| `categorical()` | Unordered multinomial |

### Hierarchical / multilevel structure

```r
# Random intercept
brm(y ~ x + (1 | group), ...)

# Random intercept + random slope
brm(y ~ x + (1 + x | group), ...)

# Multiple grouping levels (crossed)
brm(y ~ x + (1 | group_a) + (1 | group_b), ...)

# Nested
brm(y ~ x + (1 | school/classroom), ...)
```

### Distributional regression — model variance

```r
brm(
  bf(y ~ x, sigma ~ x),     # mean AND scale depend on x
  data = d, family = gaussian()
)
```

### Compile once, refit fast

```r
fit2 <- update(fit, newdata = new_d, recompile = FALSE)
```

`update()` reuses the compiled Stan model when only the data changes. The 30-second compile is a one-time cost per formula structure.

---

## 3) rstanarm — Pre-Compiled Canonical Models

`rstanarm` ships pre-compiled Stan models for the most common regression specs. Slower than custom Stan but skips the 30-second compile.

```r
library(rstanarm)

fit <- stan_glmer(
  mpg ~ wt + (1 | cyl),
  data         = mtcars,
  family       = gaussian(),
  prior        = normal(0, 5),
  prior_intercept = normal(20, 10),
  chains       = 4,
  iter         = 2000,
  cores        = 4,
  seed         = 1
)
```

### When to choose rstanarm over brms

| Choose rstanarm | Choose brms |
|---|---|
| Standard glm / glmer / polr / lm | Anything outside the canonical set |
| Quick interactive exploration | Distributional, monotonic, smooth, missing-data, custom-family |
| Want every `coef()` / `fitted()` / `predict()` to "just work" with stats verbs | Want full Stan flexibility |
| Don't have a working C++ toolchain | You have cmdstanr set up |

`stan_lm`, `stan_glm`, `stan_glmer`, `stan_polr`, `stan_betareg`, `stan_gamm4`, and `stan_jm` are the family. `posterior::as_draws()` works on both.

---

## 4) Prior Choice

Three categories, in order of recommendation.

### Weakly informative (default for everything)

Constrain to plausible scale; let data dominate. Default-pick for any modeling where you don't have strong domain knowledge.

```r
prior(normal(0, 5), class = "b")            # slope: ~95% probability in [-10, 10]
prior(normal(0, 2.5), class = "Intercept")  # for standardized predictors
prior(exponential(1), class = "sigma")      # half-normal also fine
prior(student_t(3, 0, 2.5), class = "b")    # heavier tails than normal
```

The **Stan prior recommendations wiki** (linked in §11) is the canonical source.

### Informative (when you have domain priors)

Encode prior studies, regulatory anchors, or strong biology directly. Always document the source.

```r
# E.g. published meta-analysis: log-OR ~ Normal(0.3, 0.1)
prior(normal(0.3, 0.1), class = "b", coef = "exposureyes")
```

### Conjugate / improper (avoid in modern workflows)

Conjugate priors made math tractable in pre-MCMC era. With Stan, you don't need them. `prior(uniform(-Inf, Inf), ...)` (improper) is equivalent to ML and disables most of Bayes' benefit. Avoid except for didactic purposes.

### Prior predictive checks

Before fitting, simulate from the prior alone to confirm the model produces plausible data:

```r
fit_prior <- brm(
  mpg ~ wt,
  data = mtcars, family = gaussian(),
  prior = c(prior(normal(0, 5), class = "b"),
            prior(normal(20, 10), class = "Intercept"),
            prior(exponential(1), class = "sigma")),
  sample_prior = "only"
)

pp_check(fit_prior, type = "dens_overlay", ndraws = 50)
```

If your prior produces miles-per-gallon values of 1e8, your prior is wrong. Tighten and re-check before fitting on real data.

---

## 5) MCMC Diagnostics — Always Check

A Bayesian fit that converged is informative. A Bayesian fit that didn't is misleading output. Three things to verify after every fit:

### R-hat — chain mixing

`Rhat` should be < 1.01 for every parameter. > 1.05 means chains haven't mixed; the posterior summary is unreliable.

```r
summary(fit)$fixed   # rightmost column is Rhat
```

### Effective sample size (ESS)

`Bulk_ESS` and `Tail_ESS` should each be > 400 for parameters of interest, > 1000 for inferential headlines. Low ESS means draws are autocorrelated and your CIs are noisier than they look.

```r
posterior::summarize_draws(fit)   # ess_bulk, ess_tail columns
```

### Divergent transitions

```r
# In summary output, watch for:
#   "There were N divergent transitions after warmup."
```

> 0 divergences = posterior is biased. Fix by:

1. Increasing `adapt_delta` (default 0.8 → 0.95 or 0.99)

   ```r
   brm(..., control = list(adapt_delta = 0.99))
   ```

2. Reparameterizing (e.g., non-centered random effects — brms does this automatically for many cases, but custom Stan code may need manual fix).
3. Tightening priors (often diagnostic of an under-specified model).

### Visual diagnostics

```r
library(bayesplot)
mcmc_trace(fit, pars = c("b_wt", "sigma"))           # trace plots
mcmc_pairs(fit, pars = c("b_wt", "Intercept"))       # joint posterior
mcmc_rank_hist(fit, pars = c("b_wt"))                # rank histograms (newer Rhat)
mcmc_areas(fit, pars = c("b_wt"))                    # density intervals
```

---

## 6) The `posterior` Package — Modern Posterior Object

Replaces older `as.matrix()` / `as.data.frame()` patterns. `posterior` provides a unified `draws_*` representation.

```r
library(posterior)

draws <- as_draws_df(fit)
summarize_draws(draws)   # mean, median, sd, mad, q5, q95, rhat, ess_bulk, ess_tail
```

`draws_df`, `draws_matrix`, `draws_array`, and `draws_list` are interconvertible. Most modern Bayesian R packages return or accept these.

### Custom summaries

```r
summarize_draws(
  draws,
  mean,
  ~quantile(.x, c(0.025, 0.5, 0.975)),
  prob_positive = ~mean(.x > 0)
)
```

---

## 7) `tidybayes` — Tidy Posterior Workflows

Drops posterior summaries and draws into tibbles. The most ergonomic interface for ggplot2 + dplyr workflows.

```r
library(tidybayes)
library(ggplot2)
library(dplyr)

fit |>
  spread_draws(b_wt, sigma) |>
  mean_qi(.width = c(0.5, 0.9))   # point estimate + credible intervals
```

### Posterior predictive draws on a fitted scale

```r
fit |>
  epred_draws(newdata = tibble(wt = seq(1.5, 5.5, 0.1)), ndraws = 100) |>
  ggplot(aes(x = wt, y = .epred)) +
  stat_lineribbon() +
  scale_fill_brewer()
```

### Conditional effects, but in a tibble

```r
fit |>
  add_epred_draws(newdata = expand_grid(wt = seq(1.5, 5.5, 0.5),
                                         cyl = c(4, 6, 8))) |>
  ggplot(aes(x = wt, y = .epred, color = factor(cyl))) +
  stat_lineribbon(aes(fill = factor(cyl)), alpha = 0.3)
```

### Pulling the parameters of a hierarchical model

```r
fit |>
  spread_draws(r_cyl[cyl_id, term]) |>
  median_qi(.width = 0.9)
```

`spread_draws()` and `gather_draws()` use the rlang `[[ ]]` notation to pluck deeply nested draws into tidy form.

---

## 8) Posterior Predictive Checks

Compare observed data to data the model would have generated. The single most informative check of model adequacy.

```r
pp_check(fit)                                # default density overlay
pp_check(fit, type = "stat", stat = "mean")  # is the mean reproduced?
pp_check(fit, type = "stat_grouped", stat = "mean", group = "cyl")
pp_check(fit, type = "intervals", x = "wt")  # 50/90 % intervals vs observed
```

If the model can't reproduce the data it was fit to, no inference from it is reliable.

---

## 9) Model Comparison with `loo`

Approximate leave-one-out cross-validation via the LOO-PSIS estimator. The Bayesian replacement for AIC / BIC.

```r
library(loo)

fit1 <- brm(y ~ x, data = d, ..., file = "fit1")
fit2 <- brm(y ~ x + (1 | group), data = d, ..., file = "fit2")

loo_fit1 <- loo(fit1)
loo_fit2 <- loo(fit2)
loo_compare(loo_fit1, loo_fit2)
```

Output: `elpd_diff` (positive = first model better) and `se_diff`. Difference is meaningful when `|elpd_diff| > 4 * se_diff`.

### Pareto-k diagnostic

`loo()` warns when the importance-sampling approximation breaks down for some observations. If `pareto_k > 0.7` for several observations, the LOO estimate is unreliable. Two fixes:

1. Refit with `reloo = TRUE` (does true LOO for those observations — slow but correct)
2. Switch to k-fold CV: `kfold(fit, K = 10)`

---

## 10) Decision Reference

| Task | Tool |
|---|---|
| Standard regression with default priors | `rstanarm::stan_glm()` / `stan_glmer()` |
| Custom family, distributional, monotonic, smooth | `brms::brm()` |
| Pure Stan code | `cmdstanr::cmdstan_model()` (avoid `rstan` for new code) |
| Posterior summary table | `posterior::summarize_draws()` |
| Posterior in a tibble for ggplot | `tidybayes::spread_draws()` / `epred_draws()` |
| Convergence diagnostics | `summary(fit)`, `bayesplot::mcmc_*` |
| Model comparison | `loo::loo_compare()` |
| Prior predictive check | `brm(..., sample_prior = "only")` + `pp_check()` |
| Posterior predictive check | `pp_check(fit, ...)` |
| Refit with new data, no recompile | `update(fit, newdata = ..., recompile = FALSE)` |

---

## 11) Key References

- **Statistical Rethinking 2e (McElreath)**: https://xcelab.net/rm/statistical-rethinking/
- **brms documentation**: https://paul-buerkner.github.io/brms/
- **rstanarm**: https://mc-stan.org/rstanarm/
- **tidybayes**: https://mjskay.github.io/tidybayes/
- **posterior**: https://mc-stan.org/posterior/
- **bayesplot**: https://mc-stan.org/bayesplot/
- **loo**: https://mc-stan.org/loo/
- **cmdstanr**: https://mc-stan.org/cmdstanr/
- **Stan prior choice recommendations**: https://github.com/stan-dev/stan/wiki/Prior-Choice-Recommendations
- **brms hierarchical models vignette**: https://paul-buerkner.github.io/brms/articles/brms_multilevel.html
- **tidybayes for brms**: https://mjskay.github.io/tidybayes/articles/tidy-brms.html
