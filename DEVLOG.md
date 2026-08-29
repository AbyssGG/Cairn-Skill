# DEVLOG

<!-- 最新条目置顶。由 Cairn-Skill 维护。 -->

## 2026-08-29 · 技术日志

**改了什么**

- 在根级 `SKILL.md` 中实现 Cairn 的完整工作流：从只读 git 历史采集事实、推断增量范围、选择输出形态，到把新条目写入日志顶部
- 为技术日志、Release Note 和叙事长文定义最小结构，并在 `references/templates.md` 中提供完整模板与示例
- 加入敏感信息红线、merge commit 去重、monorepo 子路径限定、非 git 目录降级和输出语言优先级规则
- 提供英文 `README.md` 与中文 `README.zh-CN.md`，覆盖 Trae 项目级、全局和 zip / `.skill` 导入，以及 Claude Code 和 Kiro 的目录安装方式
- 按 Apache-2.0 补齐 `LICENSE`、`AUTHORS`、贡献指南、行为准则和 GitHub Issue / PR 模板
- 明确 Isvik 的准确兼容关系：Cairn 对模型后端无感知；当 Trae 通过 OpenAI / Anthropic 兼容端点使用 Isvik 时，整条流程可留在本机

**为什么**

直接让 AI 写开发日志容易编造事实、重复覆盖旧提交，或把技术日志写成营销文案。Cairn 把事实来源、增量锚点和输出形态写成可检查的规程，让日志中的每一句话都能追溯到仓库证据。

**踩的坑**

- Trae 导入包要求 `SKILL.md` 位于压缩包根级；直接在 Windows 资源管理器里压缩整个目录会多套一层目录，因此改用明确列出输入文件的 `Compress-Archive` 命令
- `git grep -E` 的 alternation 必须写成 `TODO|FIXME|XXX`；多余反斜杠会把 `|` 变成字面量
- monorepo 的 `-- <path>` 只能追加到接受 pathspec 的 git 命令，不能机械地追加到 `git rev-parse`、`git branch`、`git describe` 或 `git tag`

**下一步**

- 按 `CONTRIBUTING.md` 手动执行 T1–T20；其中 T8（敏感信息不进入日志）和 T18（Trae 导入分发包）优先级最高

<sub>基于用户需求与当前文件状态，无 git 记录</sub>
