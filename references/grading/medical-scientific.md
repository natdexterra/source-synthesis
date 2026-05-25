# Evidence grades — medical, biomedical, and scientific research

Letter scale for clinical trials, biomedical literature, public-health, and adjacent corpora. Use alongside `references/evidence-grades.md` (universal principles).

Roughly analogous to GRADE / evidence-pyramid hierarchies, but tuned for source-synthesis: the goal is to make the **provenance** of each claim auditable, not to compute a single quality score per study.

## Grades

### A — Pre-registered high-quality RCT or rigorous systematic review

A claim resting on:
- a pre-registered Phase-3 randomized controlled trial with a primary endpoint that matches the claim,
- a Cochrane-grade systematic review or pre-registered meta-analysis with low heterogeneity, OR
- a large pragmatic trial with explicit primary endpoint, intention-to-treat analysis, and pre-specified outcomes.

Requirements: pre-registration ID (or DOI of the protocol), trial identifier, named primary endpoint, sample size, effect size with confidence interval.

Example: "Semaglutide 2.4 mg reduced major adverse cardiovascular events by 20% vs. placebo (HR 0.80, 95% CI 0.72–0.90) in SELECT (NCT03574597, n=17,604, primary endpoint pre-specified)."

### B — Smaller RCT or high-quality prospective cohort with hard endpoint

A claim resting on:
- a single-site Phase-2 RCT, an early-phase trial, or a smaller pragmatic RCT,
- a prospective cohort with a hard clinical endpoint (mortality, biopsy-confirmed disease, registry-confirmed event), OR
- a registry-based study with adequate confounding control.

Example: "In the MIND-AD-mini trial (n=137, 6 months), the MIND diet improved cognitive composite score vs. control (β=0.18, p=0.04)."

### C — Large observational cohort or case-control study

A claim from a large observational dataset — prospective or retrospective cohort, nested case-control, electronic-health-record analysis, or matched case-control with adequate adjustment. Effect sizes reported, confounders named.

**Subtypes** (use the tag in the grade field):

- `C-cohort`: prospective or retrospective cohort study. Example: "In the UK Biobank (n=502,629, mean follow-up 8.9 years), self-reported sleep <6 h/night was associated with dementia (HR 1.30, 95% CI 1.18–1.43, adjusted for age, sex, APOE)."

- `C-case-control`: matched case-control study, ideally with clear matching strategy.

- `C-registry`: registry- or claims-database analysis. Example: "Semaglutide users showed 37% lower dementia incidence vs. matched non-users in a US EHR cohort (n=215,000, 3-year follow-up)."

Why subtypes matter: registry analyses are vulnerable to channeling bias and incomplete outcome capture; prospective cohorts have stronger temporal ordering; case-control is fastest but most exposed to recall and selection bias. The subtype tells a downstream reader where the weak point likely is.

### D — Mechanistic, animal, or cross-sectional study

A claim from in-vitro work, animal models, ecological studies, cross-sectional surveys without temporal ordering, or pilot human studies with surrogate endpoints. Useful for mechanism but not for clinical effect size.

Example: "Intermittent fasting improved hippocampal neurogenesis in C57BL/6 mice (n=12 per arm, 8 weeks)."

Distinguish between what the mechanistic study literally shows (grade D) and clinical extrapolation from it (grade E).

### E — Expert review, clinical guideline, narrative synthesis

A claim from a narrative review, clinical practice guideline, editorial, consensus statement, or position paper. The reasoning may be sound, but it is interpretation of evidence, not new evidence.

Example: "The 2024 AAN guideline recommends physical activity ≥150 min/week for adults with mild cognitive impairment (Level B recommendation)."

Also applies to scholarly evaluative judgments ("the most promising intervention," "clinically meaningful effect," "well-established that…").

### F — Case report, case series, anecdotal clinical observation

A claim from a single patient case, small uncontrolled case series, or clinician anecdote in a published source. May generate hypotheses but does not establish effect.

Example: "Three patients with refractory depression showed remission after psilocybin-assisted therapy (Carhart-Harris et al., 2016, n=3)."

### G — Marketing, popular media, or unsourced web content

A claim from a supplement label, wellness-industry source, popular article, podcast transcript, or social-media post that does not cite primary literature. May be correct, but cannot be trusted without tracing to a primary source.

Example: "Omega-3 supplements 'support brain health' (manufacturer landing page, no citation)."

## Worked example of grading by weakest element

If a claim says "GLP-1 receptor agonists protect against cognitive decline" — there is observational signal from cohort studies (grade C) but the EVOKE / EVOKE+ Phase-3 RCTs (Nov 2025) failed to confirm a cognitive benefit. The claim as a general assertion gets the weaker grade.

Solution: split.
- "A retrospective EHR cohort (n=215,000) reported 37% lower dementia incidence in semaglutide users vs. matched controls" = grade `C-registry`.
- "EVOKE and EVOKE+ Phase-3 RCTs did not demonstrate cognitive benefit of semaglutide vs. placebo in early Alzheimer's disease (primary endpoint not met, Nov 2025)" = grade A.
- "GLP-1 agonists protect against cognitive decline" as an unqualified clinical claim = grade E (interpretation), and must be flagged as contradicted by A-grade evidence.

All three findings are real. They answer slightly different questions and rest on different evidence types.

## Domain-specific decision rules

- **Effect size without confidence interval drops one grade.** A trial without reported CI is harder to weight.
- **Surrogate endpoint** (biomarker change without clinical event) keeps the trial type but adds a `(surrogate)` tag, because surrogate endpoints frequently fail to translate to clinical benefit.
- **Industry-funded trials** get their primary grade but add an `(industry)` tag in the bracketed notes.
- **Pre-print vs. peer-reviewed**: pre-prints drop one grade until peer-reviewed publication.
- **Animal-to-human extrapolation** by a review author = E, even when the underlying animal study is D.
- **"It is well-established that…"** without citation = G unless the underlying evidence can be identified from context.
- **Meta-analysis of low-quality studies** does not inherit A — grade by the constituent study quality, not by the meta-analysis label.
- **Pre-specified subgroup effects drop one grade** vs. the trial's primary analysis. Pre-specified subgroups carry more weight than post-hoc subgroups, but less than the primary endpoint — subgroup analyses are higher-variance and are routinely over-quoted in downstream content. Example: ACHIEVE (hearing-aid intervention) — primary analysis null over 3 years; pre-specified at-risk subgroup showed 48% cognitive-change reduction. The trial itself is A-grade; the "48% reduction in at-risk subgroup" claim is graded B and must always be presented with "in the pre-specified at-risk subgroup; primary analysis was null."
- **Post-hoc subgroups drop two grades** vs. the primary analysis (typically landing at C or D depending on the underlying trial), because post-hoc selection compounds multiple-comparison risk on top of variance.
