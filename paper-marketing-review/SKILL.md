---
name: paper-marketing-review
description: Revise and audit a drafted academic manuscript or section. Map experiments and results to intended conclusions, let authors select supporting evidence and results to report neutrally, preserve the manuscript's narrative and style, and check cohesion, repetition, contradictions, and defensive prose. Deliver revised LaTeX or an original-versus-revised Markdown file. Triggers include 成稿后修改、论文包装、论文审查、全文或章节审查、原文和修改文对照.
---

# Paper Marketing & Review

Revise an existing manuscript by making its scientific contribution easier to follow and keeping each claim within its evidence. Use the author's research question, narrative logic, voice, and disciplinary conventions as the starting point. Keep the manuscript language unless the author asks to change it. Use the user's language for discussion and audit notes.

## Start from the draft

- With a full manuscript, revise and audit across its sections. With a chapter, section, or excerpt, keep edits within the supplied scope. For scoped edits, automatically look for the corresponding full manuscript in available project files or connected sources. Use a confidently matched manuscript to verify the section's role and cross-references. Flag out-of-scope changes as notes. If the full text is unavailable or its version is uncertain, keep the review local and state which cross-checks were unavailable.
- Use this workflow by default for a manuscript revision or paper packaging request. Ask for the draft only if it cannot be found. If the author asks for a specific task, such as abstract revision or an audit only, honor that scope. Keep the original numbered modules available on request. See [module selection and playbooks](references/command_modes.md).

## 1. Map results to conclusions and invite the author's choices

Read the draft and available evidence before asking the author to choose. Extract the conclusions the author wants the paper to make and list the experiments or results actually present, with stable result IDs and source anchors. For each result, explain which conclusion it supports, how directly, and under what conditions. Distinguish evidence that supports a claim, evidence that bears on it only indirectly, evidence that limits or conflicts with it, and results that can be reported descriptively.

For substantive revisions in which the role of results is open, show that inventory and ask the author which IDs should support the main conclusions and which should be presented descriptively without evaluative language. Recommend roles grounded in the draft. Accept partial selections, natural-language selections, or “use your recommendations.” Honor choices already supplied and skip this interaction when results are outside the requested scope. Ask for any open delivery preference in the same turn.

Retain the study's primary, secondary, and exploratory designations. An author's selection controls emphasis and placement within the manuscript. Evidence controls what the paper can claim. State relevant conflicts, null results, adverse results, and material limitations accurately when needed to interpret the conclusion or satisfy reporting requirements. Report general or secondary results using observed values, conditions, and relevant uncertainty. Omit favorable or negative verdicts and keep any necessary adjustment to the scope of the conclusion separate from the description of the result. See the [result-to-conclusion workflow](references/manuscript_revision.md#result-to-conclusion-workflow) and [claim calibration guide](references/claim_calibration.md).

## 2. Revise the argument and audit its coherence

Retain the existing narrative logic, the author's style, and the intended role of each section. Fix evidenced problems with the smallest change that resolves them. Use the manuscript's own argument to decide where new material belongs and whether a local move, merge, split, rewrite, or deletion is needed.

Test each suspect sentence for an academic function, such as stating the research problem, advancing a theoretical derivation, explaining a method, reporting a finding, supporting a mechanism, articulating the contribution, or providing a needed transition. **Delete a sentence whose sole purpose is to preempt or answer a reviewer objection. Do not soften or rephrase it.** Where a sentence also contains a substantive fact or material limit on interpretation, preserve that content in the appropriate place and remove the defensive clause. Keep reviewer-risk analysis in the audit notes unless it reveals a genuine issue the manuscript needs to address.

Audit the original and the revised draft for [the nine coherence checks](references/manuscript_revision.md#coherence-audit). Check claim strength for causality, novelty, generalization, statistical significance, and other inferential changes. Preserve numerical values, citations, qualifications, and evidence scope. Use only supported results, citations, mechanisms, validation, and inferential claims. Resolve contradictions using a traceable source. Flag unresolved conflicts outside the manuscript instead of choosing a value by intuition. See [anti-spin checks](references/anti_spin_checks.md) for risky claims and [reporting guidance](references/reporting_guidelines.md) when reporting requirements are relevant.

## 3. Deliver the selected revision

Use the format the author specifies. For a substantive revision with no specified format, offer these options in the same turn as any unresolved result choices. For a diagnosis-only request, deliver the diagnosis in the requested format.

1. **Direct LaTeX revision.** Edit the authorized manuscript source and deliver the revised `.tex` or linked set of source files. Review the diff and verify integrity of the existing project. Compile with the existing build when feasible.
2. **Markdown comparison.** Leave the manuscript source untouched and deliver a `.md` file with exact original excerpts, ready-to-use revised text, and a brief explanation tied to the analysis. Make deletions, mergers, and moves explicit, including the destination of moved text.

If the author delegates the format with no other preference, use Markdown comparison. If LaTeX was selected but the source is unavailable, locate the source or ask for it. See the [delivery and verification instructions](references/manuscript_revision.md#delivery-and-verification) and the [Markdown comparison template](assets/revision_comparison_template.md).
