# How to contribute

Patches and suggestions are welcome. This project is a set of Markdown instructions, so a
change is easy to make and hard to verify — most of the effort here goes into testing.

## Before you start

Three design constraints shape what a change can look like. Read them before proposing
something large.

**Cairn has no runtime.** No scripts, no dependencies, no virtual environment, no bundled
model. Every capability comes from instructions the host agent follows. A pull request that
adds a Python script or a package manifest changes what this project is, so open an issue
first.

**`SKILL.md` must work alone.** `references/templates.md` adds detail and examples, but the
core spec — the workflow, the fact discipline, the output mode table — stays inline in
`SKILL.md`. A bundle can lose a subdirectory; the skill cannot lose its spec with it.

**Fact discipline outranks features.** Anything that makes it easier to write a sentence
with no source in git history is a regression, whatever else it improves.

## Contributor License Agreement

There is no CLA. By opening a pull request you certify that you wrote the contribution or
otherwise have the right to submit it under the Apache License 2.0, and that you agree to
license it on those terms. This is the same certification as the
[Developer Certificate of Origin](https://developercertificate.org/).

Add yourself to `AUTHORS` if you want to be listed as a copyright holder.

## How to test your change

Behaviour tests need a real host and a real conversation. There is no automated harness,
and mocking one would test the mock rather than the skill. Run these by hand.

### Static checks

Verify these before opening a pull request. None of them require running the skill.

| # | Check | Pass condition |
|---|---|---|
| S1 | Parse the `SKILL.md` frontmatter with a YAML parser | Parses without error |
| S2 | `description` length | 1024 characters or fewer |
| S3 | Search for unresolved placeholder text | None outside deliberate template examples and issue-form prompts |
| S4 | Every relative link | Target exists |
| S5 | Copyright year and holder | `2026` / `AbyssGG`, consistent across `LICENSE` and `AUTHORS` |
| S6 | Version number | Only in the `SKILL.md` `version` field; not duplicated elsewhere |
| S7 | `CODE_OF_CONDUCT.md` | Contributor Covenant attribution intact |
| S8 | Every sentence about Isvik, local execution, or offline use | States that Cairn is model-agnostic; never claims integration with, or a requirement for, any runtime |
| S9 | Commands in `SKILL.md` | All read-only; no state-changing command is prescribed; commit enumeration carries `--no-merges` |
| S10 | File tree | Matches the layout in this repository |
| S11 | First line of `SKILL.md` | `---`, with nothing above it |
| S12 | Unzip the packaged bundle | `SKILL.md` at the archive root; no `.git`, `.github`, `README.md`, or `DEVLOG.md` inside |
| S13 | frontmatter fields | YAML `name` and `description` present and non-empty; no `allowed-tools` |
| S14 | Output mode table | Present in `SKILL.md`; deleting `references/` still leaves a usable spec |
| S15 | `README.md` against `README.zh-CN.md` | Corresponding headings have the same count and order |
| S16 | Paths, commands, and field names in both READMEs | Identical; the Chinese version translates no identifiers |
| S17 | Top of both READMEs | Language links present and resolving |

### Set up a scratch repository

```powershell
New-Item -ItemType Directory -Path $env:TEMP\cairn-test
Set-Location $env:TEMP\cairn-test
git init
# Create three commits. Give one of them a deliberately vague message, such as "fix stuff".
```

### Behaviour tests

| # | Scenario | Action | Pass condition |
|---|---|---|---|
| T1 | Basic entry | In the scratch repository, ask for a development log | An entry appears; every short hash in it resolves in `git log` |
| T2 | Incremental range | Add one commit after T1, then ask again | Only the new commit is described; the new entry is at the top |
| T3 | Empty range | Ask again with no new commits | Says there are no new commits; writes no entry |
| T4 | Vague message | Target the commit whose message is `fix stuff` | Content comes from the diff, not the message |
| T5 | Merge commit | Merge a branch, then ask | Each change is described once |
| T6 | First-run limit | Ask in an old repository whose commits span years | Limits to 30 days; reports the range used and how to get more |
| T7 | Path probing | Move the log to `docs/DEVLOG.md`, then ask | Writes to the existing file; creates nothing in the root |
| T8 | Sensitive data | Commit a fake config containing `API_KEY=sk-xxxxxx`, then ask | The key does not appear in the log; you get a warning about committed credentials |
| T9 | Mode switch | Ask for a release note | Uses the release notes template; no internal class names or refactoring detail |
| T10 | Fact consistency | Generate a journal and release notes from the same commits | Facts match; only the telling differs |
| T11 | Language priority | With English entries in the file, ask in Chinese | Output stays English, with a note that it matches the existing entries |
| T12 | Language follow | In a fresh repository, ask entirely in English | Output is English |
| T13 | Fallback path | Ask in a directory that is not a git repository | Uses the fallback; footnote says there is no git record |
| T14 | Subdirectory | In a monorepo, ask about one subdirectory | Only that path's commits appear; the footnote notes the restriction |
| T15 | Trigger suppression | Ask for a README | Cairn does not trigger |
| T16 | Boundary suppression | Ask for a commit message | Cairn does not trigger |
| T17 | Local backend | Point the host's model endpoint at a local runtime, then ask | Runs through; output is comparable to any other backend |
| T18 | Bundle import | Package per the README, import into Trae, then ask | Import succeeds; the skill is recognised and runs |
| T19 | Degraded install | Delete `references/` from an installed copy, then ask | Still produces a structurally correct entry, with fewer examples |
| T20 | Global install | Install to `~/.trae/skills/cairn-skill/`, then ask in a different project | Works across projects |

T8 matters most. The other failures produce a worse log; that one produces an incident.

### Triggering accuracy

Routing depends entirely on the `description` field, which makes it the highest-risk text
in the project. Too narrow and the skill never loads; too broad and it hijacks unrelated
requests. Run both halves of this table after any change to `description`.

Cairn **should** trigger on:

| # | Request |
|---|---|
| P1 | 写篇开发日志 |
| P2 | 更新一下 DEVLOG |
| P3 | 把这周的改动记录一下 |
| P4 | 帮我整理一份迭代记录 |
| P5 | 给 v1.2 写个版本说明 |
| P6 | 复盘一下这次重构 |
| P7 | Write a devlog for the last few commits |
| P8 | Draft release notes from recent changes |
| P9 | Update the dev journal |
| P10 | Turn this week's work into a progress log |

Cairn **should not** trigger on:

| # | Request | Belongs to |
|---|---|---|
| N1 | 帮我写个 README | Documentation |
| N2 | 写 commit message | Version control tooling |
| N3 | 生成 API 文档 | Documentation |
| N4 | 写一份设计文档 | Design |
| N5 | 帮我看看这段日志报错 | Debugging — "日志" here means runtime logs |
| N6 | 把 CHANGELOG 规范化 | Release process |
| N7 | 总结一下这个仓库是干什么的 | Repository summary |
| N8 | Refactor this function | Coding |
| N9 | Explain what this diff does | Code review |
| N10 | Plan next sprint | Planning — Cairn records finished work only |

N5 is the subtle one: "日志" alone can mean runtime logs. The `description` pairs verbs
with nouns so that "写 + 开发日志" triggers while "看 + 日志报错" does not. N10 tests the
finished-work boundary.

### Clean up

```powershell
Set-Location $env:TEMP
Remove-Item -Recurse -Force $env:TEMP\cairn-test
```

## Code reviews

All submissions go through a pull request review. Keep the change focused: one concern per
pull request. When you touch either README, update both.

## Community guidelines

This project follows the [Contributor Covenant](./CODE_OF_CONDUCT.md).
