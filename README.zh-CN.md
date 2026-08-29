# Cairn-Skill

一个从真实仓库历史生成开发日志的 Agent Skill —— 不靠印象，靠事实。

[English](./README.md) | 中文

## 关于

Cairn 是登山者堆起的石堆路标，用来标记已经走过的路。这个 skill 对代码库做同一件事：把已经完成
的工作记录成后来者能跟得上的形式。

不加约束地让 AI"写篇开发日志"，产出通常有三个毛病：

- **编造。** 补出没实现的功能，编出没测过的性能数字。
- **范围漂移。** 不知道该写哪段时间，把上个季度的事又写一遍，或者漏掉刚做完的。
- **文体错配。** 给用户看的版本说明里塞满内部重构细节；给自己看的技术日志写成营销文案。

Cairn 逐条对应处理：把每一句话锚定到事实源、从上一条条目推断增量范围、显式区分三种输出形态。

验收标准只有一句：**日志里的每一句话，都能在 git 历史、diff 或文件内容里找到出处。**

Cairn 是一套规程，不是程序。零依赖、无虚拟环境、不捆绑模型，只用宿主 agent 已有的两项能力：
执行命令、读写文件。

## 快速开始

### Trae 项目级

放置 skill 目录，使 `SKILL.md` 位于其根级：

```
.trae/skills/cairn-skill/SKILL.md
```

### Trae 全局

```
~/.trae/skills/cairn-skill/SKILL.md
```

### Trae 导入压缩包

Trae 也接受 `.zip` 或 `.skill` 文件，要求 `SKILL.md` 位于**压缩包根级**。用
[打包](#打包)一节的命令生成，然后在 IDE 里导入。

根级 `SKILL.md` 以 YAML frontmatter 开头。Trae 通过其中非空的 `name` 与 `description`
字段识别技能并判断何时加载。

### Claude Code 与 Kiro

同一份目录直接可用，无需改动，只有位置不同：

| 宿主 | 路径 |
|---|---|
| Claude Code | `.claude/skills/cairn-skill/` |
| Kiro | `.kiro/skills/cairn-skill/` |

安装后在宿主设置里刷新 skill 发现，然后在任意 git 仓库里要一篇开发日志。

## 打包

在仓库目录内执行：

```powershell
Compress-Archive -Path .\SKILL.md, .\references, .\LICENSE -DestinationPath .\cairn-skill.zip -Force
```

如果宿主偏好 `.skill` 扩展名，把产物改名为 `cairn-skill.skill` 即可，两种格式内容相同。

分发包只装运行时真正需要的文件。`README.md`、`CONTRIBUTING.md`、`DEVLOG.md`、`.github/`
属于仓库治理产物，占体积却对运行零贡献。`LICENSE` 保留 —— 分发物应当自带许可。

> **注意压缩包根级。** 在 Windows 资源管理器里右键目录选"压缩为 ZIP 文件"会额外套一层
> `cairn-skill/` 目录，压缩包内变成 `cairn-skill/SKILL.md` 而不是 `SKILL.md`，导入会直接
> 失败。请用上面的命令，然后解压确认 `SKILL.md` 在最顶层。

## 使用

用日常说法提要求即可。Cairn 会从措辞判断形态、写好条目，并告诉你用了哪一种。

| 你说 | Cairn 写出 |
|---|---|
| 写篇开发日志 | 中文的技术日志条目 |
| Write a release note for v1.2 | 英文 Release Note，只用面向用户的表述 |
| 把这周的工作写成一篇能发社区的文章 | 保留取舍过程的叙事长文 |
| 只记录 `packages/core` 的改动 | 限定在该子目录的条目 |

在一个有三条提交的仓库首次运行，会在 `DEVLOG.md` 顶部追加类似这样的条目：

```markdown
## 2026-08-29 · 技术日志

**改了什么**

- 增加增量范围推断规程，改为以条目脚注中的提交哈希为锚点，见 `SKILL.md`（`a1b2c3d`）
- 补齐 Release Note 模板的"修复"小节，见 `references/templates.md`（`e4f5g6h`）

**为什么**

原先按日期推断起点，同一天写两次日志会重复覆盖同一批提交。哈希是精确的，日期不是。

**踩的坑**

Windows PowerShell 下 `git log | sort -u` 不可用，改用 `git shortlog -sn` 取参与者统计。

**下一步**

- `references/templates.md` 中叙事长文的示例仍是占位内容

<sub>基于提交 `a1b2c3d..e4f5g6h` · 分支 `main`</sub>
```

脚注是承重结构。它记录精确的提交区间，让下一次运行知道从哪里续上，不会重复覆盖旧内容。

不在 git 仓库里时，Cairn 会明说这一点，问你做了什么，读相关文件作为辅证，并把条目标注为
`基于用户口述与文件现状，无 git 记录`。日志的可信度因此保留分层，而不是被悄悄抹平。

## 模型后端与完全离线运行

Cairn 不发起任何模型调用，也不捆绑推理运行时。它的全部内容是给宿主 agent 读的规程文本，因此
**对模型完全无感知**：把宿主指向另一个后端，Cairn 照旧工作。

这带来一个有用的结果：把宿主指向本地运行时，整条链路就在本机跑完，代码不用改一行。

[Isvik](https://github.com/AbyssGG/Isvik) 就是这样一个运行时。它在本地运行，对外暴露
OpenAI 与 Anthropic 兼容端点：

```
Trae（宿主，已安装 Cairn-Skill）
   |  OpenAI / Anthropic 兼容 HTTP 请求
   v
Isvik（本地推理运行时，Nim + OpenVINO）
   |
   v
本机 CPU / GPU / NPU
```

把宿主的模型端点设为 Isvik 的本地地址，整条链路 —— 采集历史、读取 diff、写成条目 ——
全程留在设备上。

把话说准确：Cairn 并未集成 Isvik，也不需要 Isvik。任何后端都能用。Isvik 只是其中一个恰好能让
全程离线的选项。

## 已知限制

**新条目一律插入顶部，多人同时写会冲突。** 这是有意的取舍。拆成一条一文件能避开冲突，但会毁掉
"一个文件从头读到尾"的能力，而那正是记日志的意义。团队场景建议由一人在发版前统一记录，而不是
人人各追加一条。

**范围推断依赖脚注。** 改掉或删掉最新条目的 `<sub>` 脚注，Cairn 就失去锚点，只能退回精度较低
的日期比较。

**不碰 `CHANGELOG.md`。** 那个文件遵循另一套强格式约定，属于发布流程。Cairn 不会去动它。

## 参与贡献

见 [CONTRIBUTING.md](./CONTRIBUTING.md)。本项目遵循
[Contributor Covenant](./CODE_OF_CONDUCT.md)。

## 许可

Apache License 2.0，见 [LICENSE](./LICENSE)。

Copyright 2026 AbyssGG
