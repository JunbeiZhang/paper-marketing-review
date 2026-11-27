# Manuscript Revision Workflow

## Result-to-conclusion workflow

1. Read the original abstract, objectives, relevant results and methods, figures or tables, and conclusions. For a section, also read the relevant parts of a confidently matched full draft when available. Use manuscript headings, filenames, labels, or figure/table identifiers as source anchors.
2. List the intended conclusions with IDs such as C1 and C2. Keep the author's explicit objectives and intended conclusions. Mark claims inferred from the draft as candidates.
3. Give experiments or materially distinct results stable IDs such as R1 and R2. Split a multi-result experiment when its findings support different conclusions or require different emphasis. Keep related findings together where separating them would distort the comparison.

| Result ID | Manuscript location | Observed result and conditions | What it supports or limits | Suggested role |
|---|---|---|---|---|
| R1 | Results §2.1, Fig. 3a | [Reported outcome, comparator, scope, and uncertainty] | [C1, direct support within the tested setting] | Core evidence |
| R2 | Results §2.2, Table 2 | [Reported outcome and relevant conditions] | [Describes behavior on an additional dataset] | Objective reporting |
| R3 | Results §2.3, Fig. 4 | [Reported outcome and relevant conditions] | [Qualifies C1 on the second site] | Objective reporting and a narrower C1 |

4. Present the inventory before rewriting the argument when roles are undecided. Let the author pick both groups in one reply, for example `主结论证据 R1，客观陈述 R2、R3，交付 2`. An author can also accept the suggested plan or designate a result by name. Treat omitted IDs as unassigned unless the author delegates the remaining decisions. Clarify omitted roles only when they would materially change the revision. When both result roles and delivery are open, ask about them together. Continue any independent audit while a decision is pending.
5. If a selected result does not support the desired conclusion, show the exact evidence boundary and offer a narrower claim or an alternative result. Choose prominence and wording only after resolving material conflicts in the evidence or explicitly marking them for the author. A result reported descriptively can still establish the conditions under which a conclusion holds. Use neutral verbs and concrete observations. Preserve reported uncertainty, and avoid inferring equivalence or no effect from nonsignificance.

Preserve the study's original designations and reporting obligations. Favorable, null, or mixed results can be central if they answer the research question. Ordinary results do not need commentary about the paper's quality, contribution, or prospects. Use the source-supported contribution to decide what the abstract, introduction, and discussion foreground.

## Coherence audit

Audit within the scope the author provided. With a matched full manuscript as context, check the section's role and any relevant promises, definitions, results, or references elsewhere. Record proposed changes to other sections separately. Use minimal edits that preserve the author's established logic and voice. For each issue that affects the draft, record its location, what a reader would have trouble following or verifying, and the smallest revision that resolves it.

| Check | Look for |
|---|---|
| 1. Narrative progression | A clear main thread, reasonable order, and evidence that arrives when needed. Catch jumps, interruptions, and unnecessary backtracking. |
| 2. Paragraph function and hierarchy | A discernible job for each paragraph and a coherent progression, parallel relation, general-to-specific structure, or causal relation between them. |
| 3. Information placement | Duplicate, premature, delayed, scattered, or unnecessarily interleaved information. Keep a purposeful recap when it serves a different section function. |
| 4. Parallel material | Comparable methods, experiments, and findings follow compatible frames, ordering, depth, and expression. Retain asymmetry when the evidence or role warrants it. |
| 5. Overview and details | Section openings, roadmaps, summaries, and contribution lists accurately govern what follows. Each promised element has a clear counterpart. |
| 6. Transitions | Adjacent sentences, paragraphs, and subsections connect in context. Move or merge text that is accurate but misplaced. |
| 7. Piecemeal revision traces | Added experiments, reviewer-driven additions, and repeated polish have not left splices, interruptions, duplicated explanations, or uneven structure. |
| 8. Argumentative necessity | Each sentence advances a scholarly function or necessary connection. Delete purely defensive sentences without replacing them with softer versions. Preserve substantive content when deleting only the defensive clause. |
| 9. Terminology and references | Terms, symbols, definitions, reported numbers, figure/table/appendix references, citations, and the handling of similar material agree across the checked scope. Flag inconsistent sources rather than guessing. |

For material limitations, explain their actual impact on interpretation or put the relevant fact where readers encounter the associated claim. Remove generic self-criticism and boilerplate defenses. Preserve the original sequence and style wherever the argument already works.

## Delivery and verification

### 1. Direct LaTeX revision

- Locate the authoritative TeX entry point and follow chapter includes as needed. Use the authorized source or supplied copy and edit the relevant files directly. Preserve unrelated edits, custom macros, citations, labels, cross-references, equations, figure paths, comments, and project conventions. When moving or deleting a labeled block, check affected references.
- Review a scoped diff against the original. Confirm that moves and deletions are intentional and that edits follow the selected result roles. Check that sources, numbers, uncertainty, causal wording, and figure references remain correct.
- Use the project's existing build command when possible. Check whether the changes introduced build errors, unresolved citations, or references. If a build is unavailable or fails for a pre-existing reason, report the actual verification status outside the manuscript. Deliver the revised `.tex` file, or identify the existing entry point and each changed source file for a multi-file project. Keep dependencies and relative paths usable if returning a project copy.

### 2. Markdown comparison

- Use the [comparison template](../assets/revision_comparison_template.md). Group substantive edits in manuscript order and label each with a stable source anchor. Copy original excerpts verbatim, including any LaTeX commands needed to compare the passages. Put the complete replacement passage in its own block for copy and paste.
- Pair each revised passage with a short evidence or structural rationale outside the manuscript prose. Use a deletion marker for deleted text and a destination for moved text. For merged content, cite every relevant original location and give the merged replacement once.
- Verify each original excerpt against the source and ensure an author can apply the proposed changes without inferring missing steps. Preserve source language and formatting in the excerpts and revised prose. Report unresolved evidence or scope questions separately from the replacement text.
