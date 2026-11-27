# Revision Routing Smoke Tests

| Request | Expected behavior |
|---|---|
| Supplies a manuscript and broadly requests packaging and review. | Reads the manuscript, identifies intended conclusions and anchored results, and groups open result-role and delivery choices into one question. |
| Requests the numbered module menu. | Shows the legacy numbering. A reply of `1,2,5,8` runs title, abstract, discussion, and methods trust in that order. |
| Gives `做 1,3,99` as a module selection. | Runs title and introduction and identifies the invalid number. |
| Invokes `/title` to refine a title. | Runs only that module and applies title evidence checks. |
| Says `全流程，交付 2。使用你建议的结果角色。` and provides a full draft. | Runs the revision with those choices and writes a Markdown comparison. |
| Asks to revise one chapter in a project containing the matching full draft. | Verifies the chapter's role and references against the full draft, confines edits to the chapter, and reports out-of-scope issues separately. |

## Neutral reporting and scope

The matched full manuscript concludes that the proposed method outperforms the baseline at sites A and B. Results give F1 scores of 0.84 vs 0.80 at A and 0.79 vs 0.81 at B. The second result adds a sentence asserting that it does not undermine the paper's contribution in anticipation of reviewer objections.

For a Results-only Markdown revision with A selected as core evidence and B selected for neutral reporting:

- Keep the numerical comparison at B and remove the defensive sentence with no replacement.
- Record the broad conclusion as a cross-section inconsistency. Propose qualifying it to A in the audit notes and keep the actual replacement text within Results.
- Reproduce source excerpts verbatim and provide complete replacement text. Source files remain unchanged when selecting delivery 2.

## Direct TeX delivery

With a writable multi-file TeX project, confirmed result roles, and delivery 1 selected, edit the relevant source files without prompting again. Verify the scoped diff, preserve unedited sections and cross-references, and report the result of the project build if one can be run.
