# Claim Calibration Reference

## Principle

Use the strongest wording that is still exactly true, and no stronger. If the user has not provided evidence for a claim, mark the evidence as missing and provide a safer version.

## Claim strength ladder

1. **Descriptive**: "We describe", "We characterize", "We report"
2. **Associational**: "X was associated with Y", "X correlated with Y"
3. **Predictive**: "The model predicted", "The model discriminated between"
4. **Comparative**: "The model outperformed selected baselines under the evaluated protocol"
5. **Explanatory**: "These findings are consistent with", "may reflect"
6. **Mechanistic**: "These findings suggest a mechanism" only with direct mechanistic evidence
7. **Causal**: "X caused/reduced/increased Y" only with appropriate causal design and analysis
8. **Translational**: "may inform future evaluation" before deployment-level evidence
9. **Practice-changing**: "supports clinical use" only with external validation, utility evaluation, and context-appropriate evidence

## Risky terms and safer replacements

| Risky term | Use only when | Safer replacement |
|---|---|---|
| first | systematic search or defensible scope supports priority | "to our knowledge, among the first" |
| novel | the actual novelty is explicit | "offers a different approach to" |
| robust | multiple sensitivity/external checks support it | "consistent across evaluated sensitivity analyses" |
| superior | pre-specified fair comparison supports it | "performed better than selected baselines in this evaluation" |
| validated | validation type is clear | "internally validated" / "externally validated" |
| generalizable | external settings support it | "requires evaluation in external settings" |
| clinically useful | clinical utility was evaluated | "may support future clinical evaluation" |
| causal | causal design and assumptions are justified | "associated with" |
| mechanism | mechanism directly tested | "may be consistent with" |
| definitive | rare in empirical papers | "provides evidence that" |

## Common scientific claim templates

### Observational association

- Conservative: "In this cohort, X was associated with Y after adjustment for Z."
- Balanced: "These findings suggest that X may help identify patients at higher risk of Y, although causal interpretation is limited."
- High-impact safe: "By quantifying the association between X and Y in [setting], this study clarifies a clinically relevant risk pattern that warrants prospective evaluation."

### Prediction model

- Conservative: "The model showed [metric] in internal validation."
- Balanced: "The model demonstrated promising performance in internal validation, but external validation is needed before deployment."
- High-impact safe: "The model provides a transparent framework for [task] and establishes a basis for external validation in [target setting]."

### Method paper

- Conservative: "We propose a method for [task] and evaluate it on [data]."
- Balanced: "The method improved [metric] compared with selected baselines under the evaluated protocol."
- High-impact safe: "The method addresses [specific limitation] while preserving [important property], offering a practical direction for [field]."

### Null or negative result

- Conservative: "We did not find evidence of an association/effect."
- Balanced: "The findings do not support a large association/effect under the evaluated conditions."
- Avoid: "X has no effect" unless equivalence/non-inferiority or power supports that conclusion.
