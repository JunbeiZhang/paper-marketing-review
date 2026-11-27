# Paper Marketing & Review

**English** · [简体中文](README_CN.md)

A Codex skill for revising and auditing academic manuscripts after the first draft. It helps authors show which results support the paper's conclusions, preserve the original narrative and voice, and check that the argument holds together across a section or the full manuscript.

## How it works

1. **Map results to conclusions.** The skill lists experiments and results with their manuscript locations, then explains what each result supports and under which conditions. You can choose which results to foreground as evidence for the main conclusions and which to report descriptively.
2. **Revise within the existing argument.** Describe secondary or mixed results using the observed values, conditions, and uncertainty. Delete sentences whose sole purpose is to preempt or answer reviewer objections. Retain limitations that affect how readers interpret the findings.
3. **Audit coherence.** Check narrative progression, paragraph function, information placement, parallel sections, alignment between summaries and details, transitions, traces of piecemeal edits, argumentative necessity, and consistency in terminology and references. When you submit a single section, edits stay within that section. A matching full manuscript is used for context when available.
4. **Choose how to receive the revision.** Option 1 edits and returns the LaTeX source (`.tex`). Option 2 produces a Markdown comparison with verbatim original passages, ready-to-use replacements, and reasons for changes, including deletions, moves, and merges.

## Install in Codex

Download or clone this repository and copy the entire [`paper-marketing-review/` skill folder](paper-marketing-review/) into one of these locations.

| Scope | Destination |
| --- | --- |
| Project | `<project>/.agents/skills/paper-marketing-review/` |
| User | `~/.agents/skills/paper-marketing-review/` |
| User (Windows) | `%USERPROFILE%\.agents\skills\paper-marketing-review\` |

The destination folder should contain `SKILL.md` directly. If the skill does not appear, restart Codex. [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## Quick start

Give Codex your manuscript or the section you want to revise and use the following prompt.

```text
$paper-marketing-review
Revise this draft while preserving its existing argument and writing style.
First list the results and the conclusions they support, then let me choose
how to use each result and how to receive the revision.
```

Once Codex lists the results, you can reply with your choices.

```text
Use R1 and R3 as evidence for the main conclusions. Report R2 descriptively.
Choose option 2, the Markdown comparison.
```

For a focused task, use `$paper-marketing-review /results_story` to revise the results narrative or `$paper-marketing-review /anti_spin` to check for overclaiming, unsupported causal language, and selective emphasis. [Usage examples](paper-marketing-review/examples/example_prompts.md) · [Available modules](paper-marketing-review/references/command_modes.md)

## License

[MIT](LICENSE)
