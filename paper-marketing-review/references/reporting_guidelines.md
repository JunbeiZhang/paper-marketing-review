# Reporting Guideline Reference

Use reporting guidelines as transparency scaffolds, not as proof of study quality. Ask the user which guideline applies if unclear.

## Common mappings

| Study type | Likely guideline |
|---|---|
| Randomized trial | CONSORT |
| Observational cohort/case-control/cross-sectional study | STROBE |
| Systematic review/meta-analysis | PRISMA |
| Diagnostic accuracy study | STARD |
| Prediction model development/validation | TRIPOD / TRIPOD+AI when AI methods are involved |
| Animal study | ARRIVE |
| Quality improvement | SQUIRE |
| Case report | CARE |
| Economic evaluation | CHEERS |

## How to use guidelines in this skill

- In `/methods_trust`, check whether required design, population, variables, outcomes, missing data, and analysis details are reported.
- In `/abstract`, ensure the abstract does not make claims unsupported by the reported design/results.
- In `/discussion`, ensure limitations match the design and do not appear as generic boilerplate.
- In `/anti_spin`, treat missing reporting details as a reason to weaken claims.

## Prediction model and AI papers

For prediction or AI manuscripts, pay special attention to:

- target population
- prediction time point
- outcome definition and horizon
- candidate predictors/features
- missing data handling
- train/validation/test split or resampling
- external validation
- calibration and discrimination
- decision-curve or utility analysis when clinical use is claimed
- fairness/subgroup performance when relevant
- reproducibility, code, and model availability
