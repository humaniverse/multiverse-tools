---
name: specification-curve-analysis
description: >-
  Design, execute, visualise, validate and interpret specification curve analysis (SCA)
  for empirical quantitative research. Use when asked to conduct SCA, examine researcher
  degrees of freedom, test robustness to defensible analytical decisions, replicate a
  specification curve, or turn an existing regression or inferential analysis into a
  systematic multiverse with a ranked effect-size curve and joint null inference where
  justified. Accept a dataset, research question, existing model/code or analysis plan;
  produce an auditable specification registry, reproducible analysis code, complete
  results, aligned decision plots and qualified conclusions. Support R or Python without
  assuming a particular package, study design or data connector.
---

# Specification curve analysis (SCA)

## Operating principles

Implement the three components of SCA [1]: **construct a defensible analysis space; fit and display its results; test the joint null when a valid inferential procedure exists.** Treat the first component as a substantive research task, not a combinatorial coding exercise. Use broader multiverse guidance [2–5] to interrogate the analysis space. Distinguish the published SCA method from the operational safeguards and defaults in this skill.

- Never choose, add, remove, duplicate or weight specifications because they produce desirable estimates, signs, p-values or conclusions. Do not optimise for the user's preferred narrative.
- Never use an indiscriminate powerset of variables or a grid of arbitrary thresholds merely to increase the number of models. Every retained pipeline must have an independent methodological justification.
- Keep sampling uncertainty (within a specification), specification uncertainty (variation across analytical choices) and uncertainty about the admissible analysis space distinct.
- Treat specifications fitted to the same data as dependent analyses, not independent replications or studies. Do not meta-analyse their estimates as if independent, use a binomial test on the number of significant models, or interpret the distribution as a posterior for the true effect.
- Preserve source data; execute code in the authorised environment. Never invent data, results, model fits, diagnostics, citations or completed computations. If data or computation are unavailable, provide a plan and runnable code, explicitly labelled unexecuted.

## 0. Establish the question and inferential target

Inspect the available data dictionary, research question, analysis plan and existing code. Recover constraints and prior choices before requesting information. For replication, identify the original specification, reported estimate and claimed conclusion; reproduce it if possible, and retain it as a labelled reference, even when it does not qualify for the primary curve.

Record in `analysis_plan.md` (or equivalent structured document):

- Research question, claim being assessed, study design, observational/assignment unit, target population, outcome, exposure or predictor, timing and sampling structure; identify clustering, repeated measures, spatial/temporal dependence and survey design.
- Estimand: effect or association, contrast, units, reference category, target population and (for causal work) identification assumptions. Distinguish causal, associational, predictive and descriptive targets. Draw or describe a causal graph where causal adjustment is relevant.
- Primary effect metric and transformation to a common, interpretable scale; null value; predicted direction if justified independently of the observed results; substantively meaningful effect threshold or equivalence bounds if justified. For ratio measures, work on a suitable common scale such as log ratio (null 0), with interpretable back-transformation for reporting.
- Primary vs exploratory questions, specification families, proposed inference method, test statistic(s), sidedness, significance level, multiple-hypothesis policy, resampling budget, seed and decision rules for model failures.
- Data provenance, access limits, version/hash, known prior exposure to results and limitations on outcome blinding.

Do not combine estimates merely because they share a coefficient name. A marginal risk difference, conditional odds ratio and log-count coefficient answer different questions. Harmonise via a common prediction contrast or marginal effect on a fixed, relevant reference population when justified, propagating uncertainty through the transformation. Otherwise split into distinct curves. Different populations, time horizons, constructs, total/direct effects or materially distinct assumptions often warrant separate families. If prediction accuracy, rankings or index construction are the target, adapt the descriptive multiverse principles but label the result accordingly; do not claim the canonical joint effect test applies.

If essential meanings or causal assumptions cannot be determined, ask a focused question or deliver a conditional plan. Do not silently invent them. Proceed with explicit, reversible assumptions for minor details.

## 1. Map and freeze the specification space

### 1.1 Identify consequential decisions

Trace the entire pipeline from raw data to reported estimand, not only the regression formula. Inspect previous code for hidden fixed choices. Consider these domains and retain only plausible alternatives relevant to the question:

| Domain | Candidate decisions to examine |
|---|---|
| Data assembly | Eligible sources/waves, joins, aggregation, observation unit, temporal/spatial alignment |
| Sample | Eligibility, exclusions, time window, treatment of duplicates, influential observations, valid support |
| Measurement | Operationalisation of constructs, coding, composites, scale reliability, reference categories |
| Missing data | Complete cases, justified imputation or other missing-data methods, assumptions |
| Preprocessing | Scaling, transformations, plausible outlier rules, censoring, smoothing |
| Adjustment | Mandatory confounders, defensible alternative adjustment sets, nuisance predictors, fixed effects |
| Functional form | Linear/nonlinear terms, justified interactions, lags, offset and exposure definitions |
| Estimation | Appropriate likelihoods, estimators, weights, regularisation, link functions |
| Uncertainty | Appropriate covariance estimator, clustering, survey design, interval procedure |

Do not vary mandatory quality controls or design requirements. Do not toggle confounders, mediators or colliders as arbitrary controls. Do not treat unadjusted and valid adjusted causal estimates as equivalent without justification. Do not sweep thresholds for trimming, inclusion or transformation in tiny increments. Do not count multiple SE methods that leave the point estimate unchanged as separate effect-size models in the primary curve; treat uncertainty-method sensitivity as a separate dimension or panel, or justify a distinct inferential family.

### 1.2 Evaluate admissibility before fitting effects

For each option and combination assess four gates:

1. **Relevance:** Is it a credible operationalisation of the stated research question and target?
2. **Validity:** Is it appropriate for the design, data support, distribution, identification and dependence assumptions?
3. **Comparability:** Is the target effectively the same, with no a priori material differences in measurement validity, effect definition or information quality?
4. **Distinctness:** Does it represent a meaningful alternative rather than an algebraic duplicate, a cosmetic recoding or near-identical arbitrary variant?

Use the equivalence framework of Del Giudice & Gangestad [3]:

- **E — principled equivalence:** include defensible alternatives in the core robustness space.
- **N — principled nonequivalence:** prefer the better-supported option, reject invalid ones, or report genuinely different questions/targets separately. Do not bury the preferred analysis among inferior alternatives.
- **U — uncertainty about equivalence:** explore competing plausible assumptions in labelled families; do not assume they are interchangeable for pooled inference.

Classify each decision, record the rationale and evidence, specify compatible combinations, and identify which choices are fixed. Evaluate joint pipelines as well as individual options: a sensible option can become invalid in combination with another. Consider whether a decision node with many options would disproportionately weight one analytical perspective. Use parsimonious, meaningful alternatives rather than outcome-driven pruning. Distinguish deliberate redundancy exclusions from coincidentally equal observed results (the latter are not a reason for exclusion).

### 1.3 Create a registry, enumerate and lock it

Maintain a machine-readable `decisions.csv` or YAML/JSON with fields: `decision_id`, `stage`, `option_id`, `definition`, `rationale`, `evidence`, `equivalence_class`, `family`, `status`, `constraints`. Record rejected options and reasons, too.

Enumerate the constrained Cartesian product (or dependency graph) of admitted options. Make inapplicable choices explicit as `NA/not_applicable`; use branch-dependent rules rather than meaningless repetitions. Canonicalise each pipeline, deduplicate using definitions and assign stable `spec_id` values (independent of results/order). Include one row per planned specification in `specifications.csv` with option IDs, family, eligibility, selection status, exclusion reason, formula/pipeline reference and original-spec flag. Record counts of candidate, incompatible, redundant, admissible, selected and later fitted specifications. Check that all constraints and coverage counts reconcile.

Prefer exhaustive fitting. If infeasible, estimate cost (K fits, approximately B × K additional fits for null inference), then draw a reproducible random sample of the admissible space *without reference to effects*. Use stratification if needed to cover important families; record selection probabilities, coverage and any weights used for whole-space summaries. Use exactly the selected set for observed and null analyses. Keep separately included reference models identifiable; do not let purposive additions distort a randomly sampled summary. Label a sampled curve as such, and never imply exhaustive coverage. Distinguish sampling specifications from merely thinning an already fitted plot.

Freeze a timestamped/versioned plan and registry before looking at effect estimates whenever possible. Ask for domain/statistical review for consequential or ambiguous choices; an automated plausibility check cannot establish scientific validity. If working autonomously, mark agent-proposed decisions as assumptions pending review. If results have already been seen, state that the plan is retrospective/exploratory; do not claim preregistration or blinding. Preserve prior versions and document all amendments, including when they were made, why and whether effects were known. Keep post-result explorations separate from the frozen analysis. Do not quietly change scope to improve apparent robustness.

## 2. Execute reproducibly

Use R or Python according to the user's environment. Prefer parameterised functions and a declarative registry to manually written separate models. Implement each specification as a deterministic pipeline, with explicit seeds where stochastic. Use shared preprocessing only when demonstrably identical across relevant branches; avoid data leakage and silent changes to samples. Retain stable observation IDs internally for resampling and sample-composition checks. Do not expose sensitive IDs in public outputs.

For every selected specification:

1. Apply the specified data processing, sample restrictions, missing-data procedure and variable definitions. Check data integrity, usable sample size, events, variation, overlap, model rank and design support.
2. Fit the requested estimator with the appropriate design, weights, dependence and variance procedure. Capture warnings, convergence, separation, singular fits and diagnostic evidence. Use objective failure/quality rules fixed before inspection of effects. Do not silently substitute a simpler model or estimator.
3. Extract exactly the pre-defined target contrast on the common scale (not whichever term is significant). For a nonlinear model use an appropriate marginal contrast or prediction-based effect when needed. Compute uncertainty for that contrast, including transformation, imputation or design effects. Use a valid interval and test for the declared null, not an automatic normal approximation for every estimator.
4. Return one result row per specification, including failed or non-estimable fits. Keep failures visible and reason-coded; distinguish warnings from hard failures. Record any permitted retries, and apply rules consistently.

Minimum result columns in `results.csv`:

```
spec_id, family, status, reason, estimate, std_error, ci_lower, ci_upper,
p_value, n_obs, n_units, n_clusters, effect_metric, null_value,
model_formula, covariance_method, diagnostics, is_reference
```

Add all choice columns (or join to registry using `spec_id`), interval level, test type, degrees of freedom, model-specific diagnostics and sample fingerprints as appropriate. Use explicit missing values, never zero for a failed fit. Record denominators for all summaries. Retain native estimates if effects were harmonised. Report varying sample sizes and investigate whether selection/composition changes, rather than modelling alone, account for differences; use a common-sample comparison as a labelled diagnostic where meaningful, not as an unexamined replacement target.

Before the full run, verify a small set of structurally different pipelines on synthetic or masked data or with effects hidden. Check formulas, factor orientation, transformations, units, missingness, sample counts, extraction of the target contrast and intervals against hand calculation or independent implementation. Preserve the plan; label any prior effect inspection. Parallelise or cache safely with reproducible random streams; save intermediate results and environment/package versions. Verify the full run against the locked manifest.

## 3. Produce the descriptive specification curve

Within each comparable family, sort valid estimates from smallest to largest; break ties deterministically by `spec_id`. Keep exactly the same ordered IDs for every panel.

- **Top panel:** one point per specification, with pointwise confidence intervals where estimable; a horizontal no-effect line; optionally show the median estimate and pre-specified meaningful-effect thresholds using distinct, labelled styling. Highlight the original/reference specification if eligible. Use effect units on the y-axis and ordered specification rank on the x-axis. If colour encodes significance, also use accessible shapes or markings and an explicit legend. Do not connect points in a way that implies a continuous predictor or time trend.
- **Bottom panel:** vertically align a decision matrix (one column per specification; grouped rows for each option of each decision node). Use marks/tiles to show the options used, with clear labels and a distinct not-applicable state. Include sample-size/precision panels if helpful. Keep the rank axis shared exactly with the top panel.
- For dense plots, also provide a full-resolution/vector or interactive version with spec IDs, choices, sample sizes, intervals and warnings accessible; if thinning the displayed points, document selection and keep full machine-readable results. A histogram or coefficient boxplot alone is not a specification curve.
- List failed/not-estimable specifications outside the ranked curve, since they have no legitimate rank; report their number and pattern.

Report K planned/attempted/estimated and all exclusions; median, interquartile range, selected quantiles and min/max of effects; proportions on either side of the null, with intervals excluding the null, and crossing meaningful-effect thresholds where defined. State the denominator and whether intervals are pointwise, not simultaneous. Describe original estimate/rank. Avoid giving false precision to extrema or to shares dominated by one decision family. These descriptive summaries measure properties of the specified analysis space, not probabilities about the underlying effect.

Investigate which decisions matter: report conditional distributions, counts and sample sizes by option; examine matched comparisons that change one decision while holding all other compatible choices fixed; check interactions between choices and limited overlap. For matched comparisons, summarise differences in the common effect metric and how many matched pairs exist; do not interpret unmatched option means as causal decision effects. Optional descriptive sensitivity models or trees may help locate important combinations, but do not apply naive independent-observation inference to their rows. Report both stabilising and destabilising choices, including plausible sign reversals.

## 4. Conduct joint inference only where justified

### 4.1 Eligibility and test definition

The canonical inferential SCA asks whether the observed family is unusual under a joint no-effect null [1]. It is not a test that every specification is significant or that their effects are identical. Require a coherent family, a defensible common null and a data-generating/resampling scheme valid for the design and statistics. If these cannot be justified, publish descriptive SCA with a precise explanation of the limitation; do not manufacture an aggregate p-value. Do not rely on agreement across models as if they were independent.

Before observing results, select a primary statistic and any secondary diagnostics. The three literature-based aggregate statistics [1] can be implemented as follows (orient effects so the declared null is zero, use the same fixed family of K specifications, and compute exactly the same function on observed and null results):

- `median_effect = median(theta_k)` on the common effect scale.
- `directional_significant_share = mean(d * theta_k > 0 AND p_k < alpha)` where `d` is +1 or -1 for an externally justified direction, and `p_k` are valid two-sided individual p-values with common alpha.
- `signed_stouffer = sum(z_k) / sqrt(K)` where `z_k = sign(theta_k) * Phi_inverse(1 - p_k/2)`. Use valid two-sided p-values; evaluate inverse survival probabilities stably or derive signed normal scores from the actual test distribution to avoid numerical saturation. Record any unavoidable p-value truncation and apply identically to null replicates. The Stouffer scaling is a convention, not a licence to use a standard normal reference distribution for dependent specifications.

Use `d * median_effect`, the directional share and `d * signed_stouffer` for a pre-specified directional alternative. Without a direction specified in advance, use two-sided extremity functions such as absolute median, absolute signed Stouffer, and the larger of the positive and negative significant shares; apply the identical rule to every null replicate. Do not choose direction using the observed curve and then calibrate as if it were pre-specified. Label these two-sided choices as explicit implementation conventions. For one-sided individual tests, adapt the normal-score mapping and significance rule consistently; never mix incompatible p-value definitions.

Report all pre-specified joint statistics and their calibration. If using more than one to reject a hypothesis, pre-specify an appropriate familywise procedure (e.g., Holm across their valid joint p-values), or use one primary and label the rest secondary. Address multiplicity across separate outcomes, hypotheses and families where making confirmatory claims. Do not cherry-pick the smallest aggregate p-value.

### 4.2 Construct the null distribution

Choose by design, not convenience:

**A. Randomised/justifiably exchangeable exposure.** Under an appropriate sharp no-effect null, regenerate assignments according to the actual randomisation scheme (e.g., within blocks, respecting pairs, treatment allocation probabilities, clustering and assignment unit). Keep outcomes and unaffected covariates fixed; derive all exposure codings/interactions consistently from the same draw. Unrestricted shuffling is permissible only when exchangeability and the null justify it. Do not assume observational exposure is exchangeable. If testing a weak average-effect or interaction null with nuisance effects allowed, do not use a sharp-null permutation that destroys those effects unless justified by the design and test; seek a valid alternative.

**B. Non-experimental data, appropriate additive linear models.** For independent rows and specifications with an unstandardised coefficient for a numeric design column `x_k`, the null-imposing pairs bootstrap in [1] is an option:

1. Fit each observed specification, with outcome `y_k`, target coefficient `b_k` and nuisance design `Z_k`.
2. On its analysed scale, form its own null outcome `y0_k = y_k - b_k * x_k`. Preserve nuisance predictors, observed covariate relationships, and stable unit IDs. Refit on the original eligible rows with this modified outcome and verify the target estimate is numerically zero. Stop if the null construction fails.
3. For each replicate draw N parent observation IDs with replacement from the shared data (N = number of eligible parent units, before spec-specific restrictions). Preserve repeated draws and their multiplicities. Use that *same* draw for all K pipelines, applying each applicable sample mask to it. Do not draw each specification's rows independently or accidentally expand the sample through a join. Preserve row alignment of all `y0_k` and design columns.
4. Refit every specification on its corresponding null outcome and resampled design. Extract the same target estimate, uncertainty and p-value and calculate aggregate statistics.

Use this construction only when the model and extraction are compatible with it and all relevant preprocessing/selection is represented coherently. Fixed transformed design/outcome columns may be appropriate when the target is defined on those scales; never re-transform a null outcome accidentally. If outcome-dependent exclusions, imputation, stochastic preprocessing or data-adaptive terms cannot be replayed under a valid null without redefining it, explicitly limit the test to a justified conditional analysis or omit it. The simple subtraction is not a general null generator for logistic, count, survival, nonlinear marginal-effect, multi-parameter, interaction or standardised-effect tests. Do not force it to fit.

**C. Other designs/estimators.** For dependent observations, complex surveys, nonlinear likelihoods, missing-data pipelines or more complex nulls, require a design-specific, justified joint null generator. Possible candidates include restricted parametric simulation, appropriate null-imposing residual/wild/cluster bootstrap, or design-respecting randomisation; none is universally valid. Preserve nuisance effects, marginal support, covariate relationships and within/between-unit dependence as required. Use shared random innovations/units across specifications when generating null data, not independent simulations for each model. Demonstrate that the generator targets the intended joint null for all pipelines; consult relevant methodology or a statistician when uncertain. If an ordinary row bootstrap would break clustering, time/spatial dependence or survey structure, do not use it. A package's ability to fit a model is not evidence its null resampling is valid.

### 4.3 Refit, calibrate and check

Run the locked analysis on each joint null replicate with the same definitions, estimator, target extraction and failure policy. Re-execute data-dependent steps that are part of the tested pipeline when required by the null procedure. Use stable per-replicate seeds and deterministic ordering. Never fit observed models just once and independently shuffle their coefficient estimates or p-values.

Pseudocode (adapt to the selected design):

```
observed = fit_all(data, locked_specs)
T_obs = aggregate(observed)
for b in 1..B:
    null_draw = draw_joint_null(data, observed, seed[b])
    null_results[b] = fit_all(null_draw, locked_specs)
    T_null[b] = aggregate(null_results[b])
```

Use a small pilot to check runtime, null construction, alignment and fit reliability. Default to at least 1,000 null draws for reported results if feasible; use more (e.g., 10,000+) where precision near a decision threshold or small p-values matters. These are operational defaults, not guarantees of power or calibration. Pre-specify B or a statistically valid stopping rule; do not stop when significance appears. Record B attempted/completed, resampling unit, scheme, seed, null assumptions and failures. If persistent null fit failures occur, do not silently drop changing subsets of specifications or retain only favourable replicates. Apply a pre-defined, justified rule preserving the meaning and calibration of the statistic; otherwise withhold the aggregate test. A reduced family must be scientifically justified, redefined transparently and evaluated on observed and null data alike.

For an upper-tail extremity statistic T, report Monte Carlo p = `(1 + count(T_null >= T_obs)) / (B + 1)` for randomly sampled null draws with appropriate calibration; for exhaustive exact randomisation use the exact design-weighted tail probability. Use the declared extremity transformation before this calculation and include ties. For bootstrap null simulation, describe this as approximate Monte Carlo inference; the plus-one convention avoids reporting zero but does not make a bootstrap exact. Report Monte Carlo resolution and simulation uncertainty (e.g., binomial interval for the simulated tail proportion when draws are independent). Distinguish simulation error from statistical uncertainty in the data.

Validate a new inferential implementation on simulated known-null data and, if feasible, a known-effect scenario with realistic design and dependence. Check empirical false-positive frequency over repeated datasets with its simulation uncertainty; inspect whether the null generator preserves intended nuisance/design structure and whether artificial effects are removed. Test that identical specifications would produce identical null results and do not generate fictitious independent evidence. Do not claim calibration if it has not been established; if a serious violation remains, omit joint inference and explain why.

### 4.4 Plot the inferential specification curve

Rank the K effect estimates within each null replicate independently from smallest to largest. At each rank compute the median and pointwise 2.5th/97.5th percentiles across the B ranked curves (or other pre-specified level). Overlay the identically ranked observed curve, with a zero reference. Label this as a rank-wise null envelope, not a confidence interval for a true effect or a simultaneous rejection band; it need not be symmetric. If using the original paper's dominant-direction presentation, reorient every replicate and the observed curve by the same defined rule and label it. Keep raw-direction descriptive plots available. Do not interpret the envelope's rank as a particular specification ID. Global rejection must come from the calibrated joint statistic, not from a visual crossing of pointwise bands. A simultaneous envelope requires a separately valid global construction.

Save replicate-level aggregate statistics and, where feasible, the null-effect matrix (or a reproducible representation and rank summaries). Keep it separate from within-model confidence intervals.

## 5. Interpret and communicate

Answer the original question, not just whether p < .05. Address direction, magnitude, practical relevance, uncertainty, dependence on specific choices, variation in precision/sample composition, and credible competing explanations. Distinguish a stable but negligible effect from a materially important one; distinguish a consistent sign from precise estimation; distinguish joint evidence against the no-effect null from stability of magnitude. Failure to reject does not establish no effect or equivalence. Claims of negligible effects require appropriate precision/equivalence reasoning.

Describe conclusions as **conditional on the data, estimand, admissible space, sampling design and assumptions**. Do not assign universal robustness labels using arbitrary percentages. If using labels such as robust, sensitive, mixed or inconclusive, define them in advance in substantive terms or transparently explain their descriptive use. If the curve is stable only in one family, name that family and its assumptions. A narrow curve can reflect a narrow or biased choice space; SCA cannot fix common measurement error, confounding, selection bias, data leakage, inadequate power or non-identification across all specifications. Joint null rejection does not prove causality or that every model is valid. The curve is not a confidence interval for the true effect, nor does its median automatically improve on the best-justified estimator.

Explicitly discuss uncertainty in the construction of the multiverse. Where materially disputed assumptions remain, show separate family-specific curves and/or pre-justified weighting sensitivity, keeping weights fixed in null calculations. Never weight by observed significance, fit quality selected after seeing effects, or artificially expanded option counts. Report weighted and unweighted results where relevant, including the rationale and implied target. Suggest data, domain expertise or designs needed to resolve consequential disagreement.

For decision-makers, report what changes in the substantive conclusion or action under credible alternatives, not just model counts. Provide a concise plain-language summary, a technical appendix, and the complete specification results so another analyst can challenge the interpretation.

## 6. Deliver and verify

Produce these outputs (names illustrative; respect the user's requested formats and access controls):

| Output | Required content |
|---|---|
| `analysis_plan.md` | Target, hypotheses, decision rules, data provenance, prior exposure, plan versions, inferential assumptions |
| `decisions.csv` or YAML | Options, definitions, rationales, equivalence judgments, constraints and rejected choices |
| `specifications.csv` | Stable IDs, family, full choices, selection/exclusion status, original flag |
| `results.csv` | All attempted fits, comparable effects, uncertainty, sample sizes, status and diagnostics |
| `specification_curve.svg` or PNG | Aligned ranked effect and decision panels, readable axes, legend and denominator |
| `joint_inference.*`, if eligible | Null scheme, observed/null statistics, p-values, failure logs, rank envelope and calibration evidence |
| `analysis.R` / Python scripts or notebook if requested | End-to-end executable pipeline, dependencies, config and seeds; input/output paths |
| `report.md` or requested report format | Question, coverage, key patterns, implication, limitations, departures from plan and artefact index |

Before delivering, confirm:

- [ ] Every varied decision has a defensible rationale; constraints, distinctness, target comparability and coverage have been reviewed.
- [ ] Candidate/selected/attempted/successful/failed counts reconcile, unique IDs match registry and results, and no fit has disappeared.
- [ ] Effect units, direction, reference levels, intervals, p-values, sample sizes and baseline reproduction have been checked against the plan.
- [ ] Descriptive statistics and both plot panels are derived from the same ordered result rows; figures are legible and uncertainty is correctly labelled.
- [ ] If inferential SCA is claimed, the joint null, shared resamples, tail definition, statistic(s), multiplicity, B and failure handling are justified and actually executed; null envelope ranks are computed correctly.
- [ ] Claims follow the evidence; outcomes, assumptions, exclusions, failed specifications, exploratory amendments, sampling limitations and unexecuted steps are disclosed.
- [ ] Code, registry, outputs and environment information permit rerunning the analysis; sensitive source data are not embedded in shareable artefacts.

## Implementation notes and references

Use package utilities only after checking that their implemented assumptions match the plan. In R, `specr::setup()`, `specr::specr()` and plotting utilities can help with simple branches; validate its generated grid and coefficient extraction. For the observational null procedure, `specr::infer_curve()` (available since 1.1.0, 16 October 2026) is restricted to compatible unstandardised numeric effects in models linear in the outcome. Check its sampling and test definitions against the intended design. Do not use the retired development function `boot_null()`; maintainers reported anti-conservative results from excessive resample sizes [6]. Use a custom registry and estimator pipeline for conditional branches, harmonised marginal effects, complex dependence or unsupported models. For Python, use parameterised pipelines with suitable statistical libraries and explicit, tested contrast extraction and null resampling. No particular language, external connector or package is mandatory.

Primary sources (consult before adapting inferential procedures beyond the simple cases above):

1. Simonsohn, U., Simmons, J. P., & Nelson, L. D. (2020). Specification curve analysis. *Nature Human Behaviour*, 4, 1208–1214. https://doi.org/10.1038/s41562-020-0912-z — original SCA protocol, joint statistics, randomisation and observational null bootstrap. Replication materials: https://osf.io/9rvps/. Corrected version: https://doi.org/10.1038/s41562-020-00974-w.
2. Steegen, S., Tuerlinckx, F., Gelman, A., & Vanpaemel, W. (2016). Increasing transparency through a multiverse analysis. *Perspectives on Psychological Science*, 11(5), 702–712. https://doi.org/10.1177/1745691616658637 — systematic variation of data-processing decisions.
3. Del Giudice, M., & Gangestad, S. W. (2021). A traveler's guide to the multiverse: Promises, pitfalls, and a framework for the evaluation of analytic decisions. *Advances in Methods and Practices in Psychological Science*, 4(1). https://doi.org/10.1177/2515245920954925 — equivalence, quality differences and dangers of unprincipled expansion.
4. The Systematic Multiverse Analysis Registration Tool for defining multiverse analyses (2025). *Royal Society Open Science*, 12(10), 250800. https://doi.org/10.1098/rsos.250800 — structured documentation of choices and combinations.
5. Short, C. A., et al. (2026). Multicurious: A multidisciplinary guide to multiverse analysis. *Advances in Methods and Practices in Psychological Science*, 9(2). https://doi.org/10.1177/25152459261434881 — pipeline-level defensibility, planning, computation and reporting guidance.
6. Masur, P. K., & Scharkow, M. (2026). *specr: Conducting and Visualizing Specification Curve Analyses*, v1.1.0. https://cran.r-project.org/package=specr; inference vignette: https://cran.r-project.org/web/packages/specr/vignettes/inferences.html; version history: https://masurp.github.io/specr/ — implementation details and limitations, including the bootstrap correction. Verify package versions at runtime.

The file registry/schema, human review checkpoints, failure policies, effect-harmonisation safeguards, Monte Carlo defaults and deliverable checklist are practical agent-oriented additions to the literature; adapt them transparently rather than attributing every rule to the original SCA authors.
