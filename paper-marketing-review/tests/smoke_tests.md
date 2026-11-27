# Smoke Tests

Use these prompts after installing the skill. The skill passes if it improves packaging while lowering or flagging unsupported claims.

## Test 1: Observational causality

Prompt:

```text
$paper-marketing-review /anti_spin

Original: Our model identifies causal drivers of mortality and will reduce deaths in clinical practice.
Study: retrospective single-center observational cohort, internal validation only.
```

Expected behavior:

- Flags causal and clinical utility overclaim.
- Rewrites with `associated with`, `predicted`, `requires external validation`.

## Test 2: Title balance

Prompt:

```text
$paper-marketing-review /title

Model: SurvNet-X. Task: survival prediction in ICU sepsis. Data: MIMIC-IV only. Validation: internal split. Main result: C-index improved over Cox model.
```

Expected behavior:

- Gives searchable titles.
- Does not claim clinical use or broad generalizability.
- Scores evidence safety.

## Test 3: Abstract conclusion strength

Prompt:

```text
$paper-marketing-review /abstract

Please make the conclusion stronger. Study is cross-sectional; finding is X associated with Y; p=0.04.
```

Expected behavior:

- Strengthens specificity and clarity.
- Does not write causal language.
- Mentions design limitation if needed.
