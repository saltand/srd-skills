---
name: srd-defect-cause
description: Use this skill only when the user explicitly names `$srd-defect-cause` or `srd-defect-cause` in the prompt and asks to generate a defect cause text from a defect/work-item description plus one or more git commit SHAs. Do not use for general bug analysis, code review, commit summaries, release notes, or defect writing unless this exact skill name is present.
---

# SRD Defect Cause

Generate a short Chinese defect-cause text from a defect description and one or more git commits.

## Trigger Guard

Before doing anything, confirm the user prompt explicitly contains `$srd-defect-cause` or `srd-defect-cause`.

If it does not, do not use this skill.

## Required Inputs

The prompt must include both:

- A defect or work-item description, usually containing fields such as `工作项`, `标题`, `迭代`, `重现步骤`, `期望结果`, `实际结果`.
- One or more git commit SHAs.

If the defect description is missing, ask the user to provide the defect details and stop.

If no commit SHA is provided, ask the user to provide at least one commit hash and stop.

If the `迭代` field does not contain a version number, ask the user to provide the fix version and stop. Do not guess a version from the commit date or branch.

## Commit Analysis Workflow

Work in the current git repository unless the user gives another repo path.

For each commit SHA:

1. Run `git show --stat --oneline --no-renames <sha>` to understand the change size and modules.
2. Run `git show --name-only --format=fuller --no-renames <sha>` to inspect the commit message, author date, and touched files.
3. Run `git show --unified=80 --no-renames <sha>` for the relevant files when the cause or solution is not obvious from the summary.
4. Inspect the surrounding code, exported APIs, callers, or adjacent files when needed to identify which user-facing flows share the changed logic.

Use the commit diff to infer the pre-fix problem and the implemented fix. If a SHA cannot be found, tell the user which hash is invalid and ask for a correct one.

## Writing Rules

Output only the final defect cause text. Do not include Markdown fences, explanations, command output, or extra sections.

Keep the language business-readable. Avoid implementation details such as function names, database fields, protocol names, or code identifiers unless they are necessary to explain the defect accurately.

For `问题原因`:

- Describe why the user-visible problem happened.
- Keep it under 50 Chinese characters.
- Prefer behavior-level wording over code-level wording.

For `解决方案`:

- Describe what was changed to prevent the problem.
- Keep it under 50 Chinese characters.
- Prefer product/behavior wording over low-level code mechanics.

For `修复版本`:

- Extract the version number from the `迭代` field.
- Example: `迭代：密信3.14.0` becomes `修复版本：3.14.0`.

For `影响范围`:

- List user-facing functions affected by the changed code, not just functions named in the defect text.
- Treat the defect title and reproduction steps as clues, then verify the real scope from touched modules, shared utilities, callers, and nearby code paths.
- Include additional impacted entry points when the same changed logic is shared by other user flows.
- Do not list a function only because it appears in the defect text if the commit/code path does not support it.
- Split distinct actions into separate numbered items when useful.
- Use four spaces before each numbered item.

When multiple commits are provided, synthesize one combined cause and one combined solution. Do not produce a separate report per commit unless the user asks for that.

## Exact Output Format

Use this exact format:

```text
问题原因：<不超过50字的原因>
解决方案：<不超过50字的方案>
修复版本：<版本号>
影响范围：
    1. <影响范围1>
    2. <影响范围2>
```

If there is only one impact item, output only `1.`.

## Example

Input defect:

```text
工作项：ZDXLZ-QMchat-501676
标题：【预生产环境】【文件】【PC】右击另存为、多选另存为在下载路径下没有同名文件的情况下 不应该在文件后加（1）
迭代：密信3.14.0
重现步骤：右击另存为、多选另存为在下载路径下没有同名文件的情况下 不应该在文件后加（1）
期望结果：右击另存为、多选另存为在下载路径下没有同名文件的情况下 不应该在文件后加（1）
```

Commit:

```text
eb86934fea305e9afbe5996d8c14c8d74d2878af
```

Output:

```text
问题原因：下载占位文件被当作已存在文件处理
解决方案：预留目标路径并完成后直接使用原文件名
修复版本：3.14.0
影响范围：
    1. 文件右击另存为
    2. 文件多选另存为
```
