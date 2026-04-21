# Claude Code Game Studios —— 仓库分析与配置指南

> 对 fork 的 `Claude-Code-Game-Studios` 模板仓库的完整解读：它是什么、能用
> Unity 做什么、不能做什么，以及想真正跑起来需要准备什么。

**分析对象：** `Donchitos/Claude-Code-Game-Studios`（v1.0.0-beta）
**日期：** 2026-04-21

---

## 目录

1. [问题 1 —— 这东西怎么工作？Unity 支持如何？需要什么环境？](#问题-1)
2. [回答 1](#回答-1)
   - [仓库本质](#仓库本质)
   - [工作原理](#工作原理)
   - [Unity 下能做什么](#unity-下能做什么)
   - [做不了什么](#做不了什么)
   - [必需的配置](#必需的配置)
3. [问题 2 —— 能不能用 Cursor 代替 Claude Code？](#问题-2)
4. [回答 2](#回答-2)
   - [Cursor 里什么会失效](#cursor-里什么会失效)
   - [你有哪些选择](#你有哪些选择)
   - [直接建议](#直接建议)

---

## 问题 1

> 我 fork 了这个公开仓库。请把所有文件都看一遍，告诉我它是怎么工作的、在 Unity
> 下能做什么、不能做什么。还有需要什么配置 —— 是 Claude 订阅、Claude API，
> 还是 Cursor 订阅？

---

## 回答 1

### 仓库本质

**Claude Code Game Studios（CCGS）** 是一个 *模板仓库* —— 里面没有任何游戏
代码。它提供的是一套为 Anthropic **Claude Code** CLI 预先配置好的"工作室"结构：

- **49 个** 专职子代理（subagent）
- **72 个** 斜杠命令（skills）
- **12 个** 生命周期钩子（hooks）
- **11 条** 按路径作用的代码规范
- **39 个** 文档模板

克隆下来，在里面打开 Claude Code，原本只有一个通用助手的会话，就会变成一个
按专业游戏工作室流程协作的 AI 团队。

目录 `src/`、`design/`、`docs/architecture/` 等当前只有 `CLAUDE.md` 占位文件
—— 这些是留给 *你自己的* 游戏内容落地的位置。

---

### 工作原理

三个机制承担了全部工作，全部都是纯 **Markdown + Bash**：

#### 1. 代理（Agents）—— `.claude/agents/*.md`

每个文件是一段带有 YAML frontmatter（`name`、`description`、`tools`、`model`、
`maxTurns`）的系统提示人设。Claude Code 的 `Task` 工具会把它们当作子代理启动。
按三层组织：

| 层级 | 模型 | 代理举例 |
|------|------|----------|
| **总监（Directors）** | Opus | `creative-director`、`technical-director`、`producer` |
| **部门主管（Leads）** | Sonnet | `game-designer`、`lead-programmer`、`art-director`、`qa-lead` |
| **专职（Specialists）** | Sonnet / Haiku | `gameplay-programmer`、`unity-specialist`、`ui-programmer` 等 |

代理只向下委派、遇到分歧向共同上级升级、绝不越界修改别人领域的文件。没什么
魔法，本质就是一套结构化的提示词工程。

#### 2. 技能（Skills）—— `.claude/skills/*/SKILL.md`

斜杠命令。每个都是 Markdown 剧本，主代理按步骤执行。例如：

- `/start` —— 首次引导
- `/setup-engine unity 2023.3` —— 锁定引擎与语言
- `/brainstorm` —— 头脑风暴游戏概念
- `/design-system` —— 分章节撰写 GDD
- `/create-epics` / `/create-stories` —— 把设计拆成工作项
- `/dev-story` —— 实现一个 story
- `/code-review`、`/architecture-review`、`/balance-check`
- `/team-combat`、`/team-ui`、`/team-audio` —— 多代理协同编排

#### 3. 钩子（Hooks）—— `.claude/hooks/*.sh`，在 `.claude/settings.json` 注册

由 Claude Code 生命周期事件触发的 Bash 脚本：

| 钩子 | 触发时机 | 作用 |
|------|----------|------|
| `session-start.sh` | 会话打开 | 显示分支 + 最近提交 |
| `detect-gaps.sh` | 会话打开 | 提示缺失文档 |
| `validate-commit.sh` | 执行 Bash commit 前 | 拦截硬编码、劣质 TODO |
| `validate-push.sh` | 执行 Bash push 前 | 对受保护分支告警 |
| `validate-assets.sh` | 写文件之后 | 检查 `assets/` 下的命名 |
| `pre-compact.sh` / `post-compact.sh` | 上下文压缩前后 | 保存/恢复会话状态 |
| `log-agent.sh` / `log-agent-stop.sh` | 子代理启停 | 审计日志 |

`settings.json` 的权限白名单会自动放行安全命令（`git status`、`ls`、
`pytest`），并禁止危险命令（`rm -rf`、`git push --force`、读取 `.env`）。

工作流被明确设定为 **协作式、非自主式**。每个代理都被要求：

> 提问 → 列选项 → 用户决定 → 展示草稿 → *"我可以写入到 X 吗？"* → 批准 → 写入。

不存在"偷偷提交"这回事。

---

### Unity 下能做什么

Unity 是三种预置引擎之一，支持完整。执行 `/setup-engine unity [版本]` 会在
`CLAUDE.md` 和 `.claude/docs/technical-preferences.md` 固定 Unity + C#，并激活
以下专职代理：

| 代理 | 职责范围 |
|------|----------|
| `unity-specialist` | 总控 —— MonoBehaviour vs DOTS、URP/HDRP、项目设置、包管理 |
| `unity-dots-specialist` | ECS、Jobs、Burst、混合渲染器 |
| `unity-shader-specialist` | Shader Graph、VFX Graph、URP/HDRP 定制 |
| `unity-addressables-specialist` | Addressables、异步加载、内存、CDN |
| `unity-ui-specialist` | UI Toolkit / UGUI、数据绑定、输入 |

**在 Unity 下，具体能得到：**

- 完整的设计流水线：brainstorm → GDD（8 段式）→ ADR → 架构评审 → epics →
  stories → 编码实现 → story-done 验收闸
- 按 `.claude/rules/*.md` 路径作用域强制的 Unity 专属 C# 规范：
  - 禁止 `FindObjectOfType`
  - 在 `Awake` 缓存 `GetComponent`
  - 使用 `[SerializeField] private` 而非 public
  - 用 Addressables 替代 `Resources.Load`
  - 使用 `NonAlloc` 版本的物理 API
  - 强制对象池 `ObjectPool`
  - 使用新版 Input System
- `/code-review`、`/architecture-review`、`/balance-check`、`/perf-profile`、
  `/smoke-check` 等技能针对 Unity 习惯调优
- CI 提示 —— 模板内置了 Unity 使用 `game-ci/unity-test-runner@v4` 做无头测试
  的约定
- 团队编排技能（`/team-combat`、`/team-ui`、`/team-audio` …）可以一次调动多个
  代理并行协作

---

### 做不了什么

- **它不会启动 Unity、不会编译 C#、不会按下"Play"**。Claude Code 是终端工具，
  无法打开 Unity 编辑器、烘焙光照、导入 FBX 或查看 Game 视图。你仍然要自己
  打开 Unity，代理只能写脚本、审脚本。
- **它不生产美术、音频或 3D 模型**。`/asset-spec` 这类技能生成的是 *规格说明
  和 AI 生图提示词*，不是素材本身。
- **不做 Playtest 自动化**。画面保真度、手感、输入响应、平台渲染差异这些
  被明确列为"不可自动化"，需要你在真机上测。
- **不是真正的全自动执行**。每一次写入都要你批准。这是设计使然 —— 别指望
  "一夜之间给我做个游戏"。
- **不内置 Unity SDK、MCP 服务器或编辑器插件**。它不会替你装包，也不会调用
  Unity Asset Store。
- **引擎知识过期风险**。`docs/engine-reference/` 目录要 *你自己* 通过
  `/setup-engine` 填入 Unity 版本信息。本仓库默认放的是 Godot 4.6。模型训练
  数据有滞后，超出截止日期后的内容，只能依赖你提供的参考文档。
- **没有多人联机基础设施、没有托管、没有商店提交**。仓库里有
  `release-manager` 和 `network-programmer` 代理，但它们只能写计划和清单，
  不能替你把包推到 Steam 或 Google Play。
- **平台方面**：在 Windows 10 + Git Bash 下测试过。钩子兼容 POSIX，但
  `notify.sh` 是仅限 Windows 的 Toast 通知。

---

### 必需的配置

真正用起来只需要 **一件** 东西：

#### Claude Code（Anthropic 的 CLI）

安装并运行：

```bash
npm install -g @anthropic-ai/claude-code
claude   # 在克隆出的仓库里运行
```

Claude Code 本身需要一个已登录的 Anthropic 账户。你有 **两条计费路径**，
任选其一即可：

| 选项 | 计费方式 | 适合场景 |
|------|----------|----------|
| **Claude 订阅（Pro / Max）** | 通过 `claude.ai` 登录，按月付固定费用，Claude Code 消耗的是订阅额度 | 每天重度使用、想要稳定预算 |
| **Anthropic API Key** | 在 `console.anthropic.com` 按 token 计费 | 轻度/偶尔使用，或团队已有 API 账单 |

两者都能解锁本仓库使用的全部功能 —— 子代理、总监用 Opus、主管用 Sonnet、
状态检查用 Haiku。仓库本身不会直接调 API，它是 *运行在* Claude Code 之内的。

#### 不需要

- **Cursor、Windsurf、Copilot 或任何 IDE 订阅** —— 都用不到。这个模板是专门
  给 Claude Code 的。
- **OpenAI / Gemini 的 API Key** —— 用不到。

#### 可选但推荐

- **Git** —— 仓库基于 Git，钩子会在提交时做校验
- **jq** + **Python 3** —— 某些钩子用它们做 JSON 校验；没有这两者钩子会
  优雅降级，不会报错
- **Unity Editor**（任何 2022 LTS+ / 6 版本）—— 代理帮你写出来的 Unity 工程
  最终要用 Unity 打开并运行。仓库不提供 Unity。

---

### 总结

可以把这个仓库理解为一套面向 Claude Code 的 *专业工作流脚手架*：它把聊天工具
变成一个具备设计评审、架构闸口、按 story 驱动的实现流程、QA 检查点的独立
工作室 —— 并且把 Unity 作为一等公民。Unity 仍然要你自己运行，代理负责
规划、设计、写代码、审代码。

**最小可用配置：** Claude Code CLI + （Claude Pro/Max 订阅 *或* Anthropic API
Key 二选一）。别的都不是硬性必需。

---

## 问题 2

> 能不能用 Cursor 代替？我们有 Cursor+Claude，不是直接的 Claude。

---

## 回答 2

**简短回答：不能直接用。** 这个仓库与 Claude Code 绑定得非常紧，Cursor 里的
Claude 不是它的替代品。

---

### Cursor 里什么会失效

Cursor 通过 API 调用 Anthropic 的模型，但 *运行外壳* 完全不同。本模板依赖的
全是 Claude Code 独有的机制：

| 能力 | Claude Code | Cursor |
|------|-------------|--------|
| **通过 `Task` 工具启动子代理** | 读取 `.claude/agents/*.md` 的 YAML frontmatter，为每个代理开独立上下文 | **没有对应物**。Cursor 有"后台代理"，但不读这个格式，也无法用 `subagent_type: unity-specialist` 这种方式调用 |
| **斜杠命令** | 读取 `.claude/skills/*/SKILL.md`，能跑 `/start`、`/dev-story` 等 | **没有**。Cursor 有自己的规则/命令在 `.cursor/` 下，格式不同，不通用 |
| **生命周期钩子** | 12 个钩子在 `SessionStart`、`PreToolUse`、`PostToolUse`、`PreCompact`、`SubagentStart` 等时机触发 | **完全没有**。所有校验、审计日志、文档缺口检测都会失效 |
| **`allow` / `deny` 权限** | 每次工具调用都校验 | **没有**。Cursor 自己有允许清单 UI，但不认 `settings.json` |
| **按代理指定模型层级**（Haiku / Sonnet / Opus） | 每个代理 `model:` frontmatter 自动路由到对应档位 | **没有**。Cursor 只有一个全局模型选择 |
| **`CLAUDE.md` 自动加载** | 层级式自动加载 | Cursor 读 `.cursorrules` / `AGENTS.md`，可能把 `CLAUDE.md` 当普通上下文加载，但语义不一致 |
| **状态栏** | 使用 `.claude/statusline.sh` | 无 |

结果是：在 Cursor 打开这个仓库，你看到的就是 ~160 份 Markdown 文件，Cursor
会把它们当普通文档对待。你得手动复制代理提示词到聊天里。**整个仓库的价值
大约损失 90%**。

---

### 你有哪些选择

#### 方案 1 —— Claude Code 与 Cursor 并用（推荐）

它们可以和平共处。你现有的 Cursor + Claude 订阅 **并不包含 Claude Code**
—— 这是两个独立产品、独立计费，尽管都来自 Anthropic。你仍然需要以下之一：

- **Claude Pro**（约 $20/月）或 **Claude Max**（约 $100–$200/月）给 Claude
  Code 使用，*或*
- 一把 **Anthropic API Key**（按 token 付费），给 Claude Code 使用。

代码仍然在 Cursor 里编辑，但工作室流程用终端跑 `claude`。很多人就是这样做的。

#### 方案 2 —— 把仓库内容搬到 Cursor

可行但费劲。你需要：

- 把 49 个代理 `.md` 重写成 Cursor 自定义代理或 `.cursor/rules/*.mdc` ——
  格式不同，`maxTurns` 这类 YAML 键没有对应项，`Task` 委派机制也要换成手动
  粘贴提示词
- 把 72 个技能改成 Cursor 斜杠命令或靠 `@` 引用的参考文档
- **钩子全部放弃** —— Cursor 里没有替代品
- **权限系统全部放弃** —— Cursor 有它自己的一套

结果是一个缩水版：*设计知识*（Markdown 剧本本身作为提示词确实很有用）还在，
但编排、安全闸口、审计轨迹全部没了。

#### 方案 3 —— 在 Cursor 的集成终端里跑 Claude Code

Cursor 自带终端。你可以 `npm install -g @anthropic-ai/claude-code`，然后在
Cursor 的终端面板里跑 `claude` —— 这样 Claude Code 完整功能就和 Cursor
编辑器并排使用。仍然要单独的 Claude Code 账户认证（Pro/Max 或 API Key），
但编辑习惯完全保留。

---

### 直接建议

想要这个仓库的真正价值，**至少花 Claude Pro 的钱**（约 $20/月），用 Claude
Code。Cursor + Claude 是另一类产品 —— 它的定位是 IDE 内结对编程，不是编排
式多代理工作室流程。你现有的 Cursor 订阅 **不能迁移** 过来。

如果你坚持只用 Cursor，那这个仓库就不是正确选择 —— 你更适合去用
`BMAD-METHOD` 或者 Cursor 原生的规则包。

---

*中文文档结束。英文版本见 `CCGS-Analysis-EN.md`。*
