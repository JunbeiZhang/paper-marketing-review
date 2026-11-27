# Paper Marketing & Review

**A Codex skill for revising and auditing an academic manuscript after the first draft.**

把手稿里的实验和结论一一对应，突出真正支撑论文主张的证据，并在保留作者叙述逻辑和写作风格的基础上检查全文或章节。

## 它如何修订手稿

1. **列出结果与结论的对应关系。** 从手稿中提取实验、数值及其图表或段落位置，说明每项结果支持哪条结论、支持到什么程度。你可以指定哪些结果支撑主结论，哪些只客观报告。
2. **沿着原稿的论证修订。** 客观陈述一般性结果，保留数值、条件和不确定性。对于只为预判或回应审稿质疑而存在的句子，直接删除。有实质论证作用的证据边界和限制会保留。
3. **检查全文或章节是否自洽。** 核对叙述主线、段落功能、信息分配、同层级内容、总述与分述、上下文衔接、局部拼接痕迹、论述必要性，以及术语和引用。只提交某一章节时，修订限定在该章，有匹配全文时会结合全文核对。
4. **按你的选择交付。** 交付 1 直接修改并返回 `.tex` 源文件。交付 2 生成 Markdown 对照，给出原文、可直接替换的修改文和修改依据，标注删除、移位或合并。

## 安装到 Codex

下载或克隆本仓库，把里面的 **`paper-marketing-review/`** 文件夹完整复制到以下任一位置。

| 使用范围 | 目标路径 |
| --- | --- |
| 当前项目 | `<project>/.agents/skills/paper-marketing-review/` |
| 当前用户 | `~/.agents/skills/paper-marketing-review/` |
| 当前用户（Windows） | `%USERPROFILE%\.agents\skills\paper-marketing-review\` |

复制后，`SKILL.md` 应直接位于上述目标路径下。若列表里暂时没看到该 skill，可以重启 Codex。[Codex skills 官方文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 快速开始

在 Codex 中提供完整手稿或需要修改的章节，再用下面的提示开始。

```text
$paper-marketing-review
请修订这份手稿，保留原有叙述逻辑和写作风格。
先列出实验结果和它们支撑的结论，再让我选择结果的角色与交付方式。
```

看到结果清单后，可以像下面这样回复。

```text
R1 和 R3 支撑主结论，R2 只作客观陈述。交付 2。
```

也可以指定任务，例如 `$paper-marketing-review /results_story` 只处理结果叙述，或 `$paper-marketing-review /anti_spin` 检查夸大、因果误写和选择性强调。[交互示例](paper-marketing-review/examples/menu_selection.md) · [全部可选模块](paper-marketing-review/references/command_modes.md)

## English summary

Paper Marketing & Review maps manuscript conclusions to their supporting results before editing. Authors choose which experiments to foreground and which results to report descriptively. The skill preserves the original narrative and voice, removes purely defensive sentences, and reviews the draft for coherence and contradictions. It can revise LaTeX source directly or deliver a Markdown file with verbatim originals, replacement passages, and reasons for the changes.

To install, copy the [skill folder](paper-marketing-review/) into your project's `.agents/skills/` or your user-level `~/.agents/skills/`. Invoke `$paper-marketing-review` with a manuscript or section.

## 许可证 / License

[MIT](LICENSE)
