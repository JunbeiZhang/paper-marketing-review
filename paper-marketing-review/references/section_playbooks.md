# Section Playbooks

## Title playbook

A strong scientific title usually balances four elements:

1. **Problem**: what question or need is addressed
2. **Object**: model, method, exposure, intervention, dataset, or population
3. **Context**: disease, domain, setting, or task
4. **Contribution**: prediction, calibration, validation, estimation, inference, explanation, synthesis, or benchmark

### Title patterns

- `[Method/model]: A [function] for [problem] in [context]`
- `[Outcome/task] prediction using [method] in [population/setting]`
- `[Exposure] and [outcome] in [population]: a [design] study`
- `External validation of [model] for [task] in [setting]`
- `Calibrating [model/type] for [decision/task] using [data]`
- `When [common assumption] fails: [specific contribution] in [context]`
- `[Short memorable phrase]: [precise subtitle]`

### Creative title guardrail

A memorable title is acceptable only if the subtitle is precise enough for search and evidence boundaries. Do not sacrifice discoverability for cleverness.

Good:

- `Beyond Discrimination: Calibration of [model] for [task] in [population]`

Risky:

- `AI Is All You Need for [clinical task]`

Reason: catchy, but likely overclaims sufficiency and clinical readiness.

## Abstract playbook

### Background

Use one sentence for importance and one sentence for the gap.

- Importance: `Accurate [task] is important for [decision/problem].`
- Gap: `However, [specific limitation] remains unclear, limiting [consequence].`

### Objective

- `To [develop/validate/estimate/compare/characterize] [object] for [task] in [population/setting].`

### Methods

Include design, data, sample, key variables, model/analysis, validation, and metrics.

### Results

Report primary results first. Include estimates and uncertainty if provided. Do not lead with a secondary result unless the user states that it is primary.

### Conclusions

Use a claim strength appropriate to the evidence.

- Development only: `requires external validation`
- Observational: `was associated with`
- Exploratory: `hypothesis-generating`
- Clinical deployment: only if supported by utility/deployment evidence

## Introduction playbook

### Paragraph 1: territory

Goal: Make the field and problem matter.

Topic sentence pattern:

- `[Problem] is a major challenge in [field] because [consequence].`

Avoid generic openings such as `In recent years, AI has developed rapidly` unless the target journal expects broad background.

### Paragraph 2: niche

Goal: Show what prior work does not yet solve and why that matters.

Topic sentence pattern:

- `Although prior studies have [achievement], [specific unresolved issue] remains uncertain, limiting [practical/scientific consequence].`

Prefer gap consequence over `few studies have...`.

### Paragraph 3: occupy niche

Goal: State what this paper does and why it is the right next step.

Topic sentence pattern:

- `Here, we [develop/validate/estimate/compare] [object] using [data/design] to address [gap].`

End with a precise contribution statement, not a hype statement.

## Results playbook

Order results by evidential hierarchy:

1. sample/cohort/data description
2. primary analysis or main model performance
3. main comparison or estimate
4. robustness/sensitivity
5. secondary results
6. exploratory/subgroup analyses
7. failure cases or error analysis

Each results subsection should start with a factual summary sentence, followed by numbers.

## Discussion playbook

### Opening

- `In this [design] study of [population/data], we found that [primary finding].`

### Interpretation

Explain what the finding may mean, while preserving design boundaries.

### Comparison

Compare with prior work by mechanism, population, method, measurement, or validation design.

### Strengths

State concrete strengths: sample, design, external validation, sensitivity analysis, transparent code, prespecified outcomes, robust measurement.

### Limitations

Each limitation should include its interpretive consequence.

Weak:

- `This study has limitations.`

Better:

- `Because the cohort was drawn from a single center, transportability to other care settings remains uncertain.`

### Implications

Link implication to evidence level.

- `may inform future evaluation`
- `supports further validation`
- `highlights the need for`
- `provides a framework for`

Avoid direct practice-change language unless justified.
