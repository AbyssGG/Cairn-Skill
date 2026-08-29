# Output mode templates

Load this file after you pick a mode in step 3 of the workflow. Each section gives the
full template followed by a worked example.

The quick reference in `SKILL.md` is enough to produce a correctly structured entry. This
file adds the detail and the examples.

## Choosing a mode

| Signal in the request | Mode | Why |
|---|---|---|
| release note, 版本说明, 更新说明, changelog entry, "what's new" | Release notes | The reader wants to know what changed for them |
| 写篇文章, 发社区, 发掘金, blog post, retrospective, 复盘 | Narrative post | The reader wants the reasoning, not just the result |
| 开发日志, devlog, 记录一下, progress log, "log today's work" | Engineering journal | The reader is you, three months from now |
| Ambiguous | Engineering journal | It is the most informative and the easiest to retell in another mode |

When one request needs two modes ("write a devlog and a release note"), collect the facts
once and write two entries. The facts must match exactly.

## Engineering journal

The default. The reader is you or a collaborator who needs to understand what happened and
why, including implementation detail.

### Template

```markdown
## <date> · Engineering journal

**What changed**

- <change>, in `<path>` (`<short hash>`)
- <change>, in `<path>` (`<short hash>`)

**Why**

<The problem that forced this change. One paragraph or a short list. Answer the question
a reader will actually ask: why now, why this way.>

**Pitfalls**

<What went wrong on the way, and what the fix was. Leave this out entirely if nothing
went wrong. Do not invent difficulty.>

**Next**

- <item with evidence in the repository: a TODO comment, an unmerged branch, an issue>
- TODO: needs detail — <a known gap you could not verify>

<sub>Based on commits `<from>..<to>` · branch `<branch>`</sub>
```

### Example

```markdown
## 2026-08-29 · 技术日志

**改了什么**

- `SKILL.md` 增加增量范围推断规程，改为以条目脚注中的提交哈希为锚点（`a1b2c3d`）
- `references/templates.md` 补齐 Release Note 模板的"修复"小节（`e4f5g6h`）

**为什么**

原先按日期推断起点，同一天写两次日志会重复覆盖同一批提交。哈希是精确的，日期不是。

**踩的坑**

Windows PowerShell 下 `git log | sort -u` 不可用，改用 `git shortlog -sn` 取参与者统计。

**下一步**

- `references/templates.md` 中叙事长文的示例仍是占位内容
- TODO: 待补充 —— 尚未验证 Kiro 宿主下的 frontmatter 解析行为

<sub>基于提交 `a1b2c3d..e4f5g6h` · 分支 `main`</sub>
```

Notes:

- Attach the short hash to each item in "What changed". It is what makes the entry
  auditable.
- "Why" is the section that makes a log worth reading a year later. A list of changes
  without reasons is just a prettier `git log`.
- Omit "Pitfalls" when there were none. An empty section invites invention.

## Release notes

The reader uses the software and does not read the source. Every line has to describe
something they can observe.

### Template

```markdown
## <version or date> · Release notes

**Added**

- <new capability, described by what the user can now do>

**Improved**

- <existing behaviour that got better, and in what way>

**Fixed**

- <the symptom the user saw, not the internal cause>
```

### Example

```markdown
## v1.2.0 · Release notes

**Added**

- Logs can now live in `docs/DEVLOG.md`. Cairn finds an existing file instead of always
  writing to the repository root.
- You can restrict an entry to one subdirectory, which keeps monorepo logs focused.

**Improved**

- The first run on an old repository no longer produces one entry covering years of
  history. It reports the range it used and how to ask for more.

**Fixed**

- Merge commits no longer cause a change to be described twice.
```

Notes:

- Version heading when a tag exists, date heading otherwise.
- Drop any section with nothing in it. Do not pad with "no changes".
- Translate internals into observable behaviour. "Refactored the range resolver" is not a
  release note; "the first run no longer covers years of history" is.
- No hash footnote here. Release notes go to users, and a commit range means nothing to
  them. Keep the hashes in the engineering journal.

## Narrative post

The reader is a stranger who might learn something. The value is in the reasoning and the
trade-offs, not the changelog.

### Template

```markdown
## <date> · <title>

**The problem**

<What was broken or missing, and who it hurt. Concrete, not abstract.>

**What I tried**

<The approaches, in order, including the ones that failed. Failed attempts are the most
useful part for a reader facing the same problem.>

**The turning point**

<The realisation or constraint that decided the design. This is the paragraph people
remember.>

**Where it landed**

<The result, and what is still open. Name the trade-off you accepted.>

<sub>Based on commits `<from>..<to>` · branch `<branch>`</sub>
```

### Example

```markdown
## 2026-08-29 · 让 AI 写的开发日志变得可信

**问题**

让 AI 写开发日志，产出通常有三个毛病：补出没实现的功能、不知道该写哪段时间、把给用户看的
版本说明写成内部重构记录。

**试过什么**

先试了把提示词写得更详细，效果有限 —— 模型缺的不是指令，是事实来源。
再试了让模型只读 commit message，结果撞上 `fix stuff` 这类提交，等于照抄一句废话。

**转折**

关键不在文体规范，在**锚定事实源**：提交列表、diff、文件内容三者之外的一律不写；commit
message 含糊时强制去读实际 diff。规范从"怎么写得好看"变成"什么不许写"。

**落到哪里**

条目脚注记录提交区间，让下一次增量推断有精确锚点。代价是多人协作时文件顶部会频繁冲突 ——
接受这个取舍，因为"一个文件从头读到尾"的价值更高。

<sub>基于提交 `a1b2c3d..e4f5g6h` · 分支 `main`</sub>
```

Notes:

- Include the failed attempts. A post that only shows the working solution teaches
  nothing.
- The turning point must be real. If the change was routine, this mode is the wrong
  choice — write an engineering journal instead.
- Name the trade-off you accepted. Every design has one, and hiding it reads as naive.

## Rules that apply to every mode

- One set of facts. Rewriting the same commits in another mode changes the telling, never
  a fact.
- The sensitive data red line (fact discipline rule 8) applies to all three modes. Release
  notes are the most likely to reach a public page, so they need the most care.
- Match the language of the existing entries in the file, not the language of this
  conversation. See "Output language" in `SKILL.md`.
- Newest entry at the top, entries separated by `---`.
