---
title: 团队 Skill 实战
description: 从 Superpowers 等社区包提炼六条可迁移模式，用练习与决策表落地团队自己的 SKILL.md 与组织 Plugin。
sidebar:
  order: 23
---

*「社区包装了一堆流程，我们真正需要的是团队自己的 PR 检查单和发布步骤，能进 Git、能 code review。」*

本章是 **第六部分 · Skill 体系** 的终点：社区包是**教材**，不是长期依赖。读完应能写出并入仓的 `.claude/skills/`，并判断何时用 Hook 代替 Skill。

前置： [Skills 机制与编写](/claude-code/skills/) → 建议 [编码向精选](/claude-code/skill-recommendations/) 与 [目录导读](/claude-code/skill-catalog/)。

---

## 六条可迁移模式

### 1. 技能链优于单块长提示

Superpowers 把「需求到合并」拆成 brainstorming → plan → execute → review → finish，每步独立 `description`。

**团队检查项：** 是否能把你们最长的粘贴提示拆成 2～4 个小技能，而不是一个 `/do-everything`？

### 2. `description` 写「时机」，不写口号

社区技能写清**做什么 + 用户什么措辞下启用**。

**团队检查项：** `description` 是否包含同事真实会说的话，例如「发 PR」「review diff」「上线 staging」？

### 3. 有副作用的流程默认仅手动

部署、合并主干等多用 `disable-model-invocation: true` 或步骤里要求人确认。

**团队检查项：** `/deploy`、生产迁移类是否禁止模型自动启动？

### 4. 长参考放附属文件

规则进 `reference.md` 或 `scripts/`，正文只写何时读取。

**团队检查项：** 单文件 `SKILL.md` 是否超过 200 行？若是，是否应拆分？

### 5. Plugin 分发成熟技能

内部流程稳定后打包组织 Plugin，与 Managed settings 一起治理。

**团队检查项：** 是否有版本号与谁可安装的记录？是否 review `allowed-tools`？

### 6. 用 Meta 技能统一质量

Superpowers 的 `writing-skills` 把「如何写技能」本身做成技能。

**团队检查项：** 是否指定一人维护「团队 Skill 风格」模板供他人复制？

---

## 练习

### 练习 1：从 writing-skills 到你们的一条流程

1. 打开 [superpowers/skills/writing-skills/SKILL.md](https://github.com/obra/superpowers/tree/main/skills/writing-skills)。  
2. 选出团队**最常粘贴**的一段提示（如 PR 描述、发布检查）。  
3. 在仓库创建 `.claude/skills/<name>/SKILL.md`，含 `description` 与 5～10 步正文。  
4. `/` 与一句自然语言各触发一次。

### 练习 2：改写 description

为「发 PR」技能写 `description`，只含同事真实说法，不用「专业」「高效」等空泛词。让队友念一句应能触发。

### 练习 3：部署类仅手动

复制 [Skills 任务型示例](/claude-code/skills/#两类内容参考型与任务型) 为模板，为 staging 部署加 `disable-model-invocation: true`，正文第一步写「向负责人确认环境」。

---

## Skill 与 Hook 分工

| 需求 | 首选 | 原因 |
|------|------|------|
| Edit 后必须跑 formatter | [Hook](/claude-code/hooks/) `PostToolUse` | 与模型记忆无关 |
| 禁止 `rm -rf` 某路径 | Hook `PreToolUse` exit 2 | 硬拦截 |
| PR 审查 checklist | Skill | 步骤多、需懒加载 |
| 探索陌生模块并写报告 | [SubAgent](/claude-code/subagents/) + Skill `context: fork` | 隔离上下文 |
| 每会话都知道的测试命令 | [CLAUDE.md](/claude-code/claude-md/) | 启动即加载 |

---

## 组织 Plugin 与治理

1. 在内部仓库 `skills/` 目录维护 `SKILL.md` 树。  
2. 按 [Plugins 章 · 创建 marketplace](/claude-code/plugins/#创建与分发-marketplace作者向) 与官方 [Plugins](https://code.claude.com/docs/en/plugins) 打包并发布。  
3. `plugin install` 写入项目或 Managed 推荐列表；新人 onboarding 文档只链 marketplace 名与版本。  
4. 与 [团队与组织级落地](/claude-code/team-organization/) 中的 PR review、Managed CLAUDE.md 对齐。

---

## 跨工具实战：一份源文件适配多端，与按角色分工

前面的模式解决「团队自己怎么写 Skill」。团队里还有一个常见问题：有人用 Claude Code，有人用 Codex CLI 或 Cursor，同一套流程要不要各写一份？社区里有两种思路值得对照：

- [wshobson/agents](https://github.com/wshobson/agents) 解决**分发**：一份源文件，生成多个编程工具的格式。
- [gstack](https://github.com/garrytan/gstack) 解决**流程**：用按角色划分的斜杠命令，把从想法到开 PR 的步骤串起来。

以下内容以两个仓库 2026 年 12 月 19 日的 README 为准。

### 案例 A：wshobson/agents，一份源文件适配多个编程 Agent

README 说明，贡献者用 Markdown 按 **Claude Code 插件格式**把每个组件只写一次；`tools/adapters/` 下的适配器生成各工具读取的格式，把模型别名映射到对应工具的模型，并在该工具支持时转换工具权限。CI 会为每个工具重新生成产物并校验，还会用已安装的 CLI 实际运行 OpenCode、Antigravity CLI 与 Pi 的产物。

| 工具 | 安装方式 | 组件与限制（README 原文归纳） |
|------|----------|------------------------------|
| Claude Code | Plugin marketplace | 源文件中的 agents、skills、commands；插件自带的 hooks 与 MCP 配置 |
| OpenAI Codex CLI | 原生 marketplace 或生成产物 | 原生安装读取源 skills；生成的 TOML agents 与由 commands 转换的 skills 走单独路径 |
| Cursor | Plugin marketplace | 源文件中的 agents、skills、commands，以及整理过的项目规则 |
| OpenCode | `make install-opencode` | 生成的 agents、skills、commands，工具权限经过转换 |
| GitHub Copilot | `make install-copilot` | 生成的 agent 配置与 skills；commands 也会变成可调用的 skills |

README 还列出 Antigravity CLI 与 Pi。目录规模：94 个插件（92 个本地插件与 2 个外部条目），本地源文件包含 199 个 agents、186 个 skills、103 个 commands。

在 Claude Code 中安装示例：

```text
/plugin marketplace add wshobson/agents
/plugin install python-development@claude-code-workflows
```

**可借鉴的做法：**

1. 团队内部也指定一种源格式，例如 `.claude/skills/` 下的 `SKILL.md`，其他工具的版本由脚本生成，避免手工同步。
2. 源文件里用模型别名（如 `opus`、`sonnet`、`inherit`），由适配层映射到各工具，对应上文第 5 条「Plugin 分发成熟技能」。
3. 生成后要校验。该仓库提供 `make generate-all`、`make validate STRICT=1` 等检查命令。

**限制：** 各工具支持的组件不同，commands 在部分工具中会变成 skills 或提示模板，工具权限的转换也取决于目标工具是否支持。README 还提醒，Codex 原生安装与生成产物的路径不同，生成副本会把过大的正文拆到参考文件中。另外，仓库中的 Verified 工作流是维护者旗下公司提供的付费产品，免费目录本身为 MIT 许可。

### 案例 B：gstack，按角色划分的斜杠命令

gstack 由 Garry Tan 开源，MIT 许可。README 的定位是：在 Claude Code、Codex CLI 等编程 Agent 中提供**斜杠命令形式的角色**。`/office-hours` 会质疑你的想法，`/review` 在 diff 中找生产环境才会暴露的 bug，`/qa` 在真实浏览器中测试，`/gstack-ship` 运行评审小组、测试并打开 PR。Codex CLI 中用 `$` 提及调用，例如 `$review`、`$gstack-ship`。

| 命令 | README 描述 |
|------|-------------|
| `/office-hours` | 从新想法开始时使用。先质疑你的问题设定，再写出后续技能会读取的设计文档 |
| `/review` | 从已有 diff 开始时使用。找出能通过 CI 但会在生产环境出问题的 bug，直接修复明显的问题，其余交给你决定 |
| `/qa` | 测试网站、API、CLI、任务或 webhook；复现 bug、修复原因、尽量补回归测试并重新验证 |
| `/gstack-ship` | 运行测试、多评审者小组（配置后包含第二个模型）和文档检查，然后打开一个在正文中列出已检查内容的 PR |

默认安装的 Core-10 还包括 `/autoplan`、`/plan-ceo-review`、`/plan-eng-review`、`/careful`、`/freeze`、`/unfreeze`。安装时还会默认向 `~/.claude/settings.json` 写入两个 Hook：拦截破坏性命令的 `PreToolUse` Hook，以及会话结束时清理时间线的 `Stop` Hook。

Claude Code 手动安装：

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

也可以用插件方式：`/plugin marketplace add garrytan/gstack`，再 `/plugin install gstack@gstack`。安装需要 Git 与 Bun。

**README 公开的评测数据（含局限）：**

| 评测 | 结果 | 局限 |
|------|------|------|
| `/gstack-ship` 首轮评审小组，Claude Opus 5.5（2026 年 11 月 23 日） | 在 30 个植入 bug 的 gstack PR 上，找出 90 次中的 71 次（78.9%），单次普通评审提示为 38 次（42.2%）；每次运行成本约 $1.60 对 $0.66 | 植入的 bug 来自 gstack 自己的 PR；预先登记的主检验中，评审小组没有被证明优于「两次普通评审加第二模型评审者」 |
| 同一评测，GPT-6.2 Sol | 64.4% 对 51.1%，95.2% 区间为 −2.0 到 +28.7，跨过零 | 区间跨零，差异不确定 |
| 破坏性命令拦截 Hook（2026 年 11 月 21 日） | 回放 254,322 条 Bash 命令，拦截 948 条破坏性命令中的 930 条（98.1%） | 探索性回放；98% 的破坏性调用来自容器运维类任务；无头运行时确认提示会变成警告 |

gstack 也会删除没有效果的技能：README 写明 `/investigate` 在对照评测中没有可测量的收益后被移除，`/cso` 的效果不如直接让模型「审计这个仓库的安全问题」。

**可借鉴的做法：**

1. 按角色拆分命令，对应上文第 1 条「技能链优于单块长提示」：想法阶段、评审、测试、发布各一个入口。
2. 有副作用的发布步骤集中到一个命令，并让 PR 正文带上检查记录，对应第 3 条「有副作用的流程默认仅手动」。
3. 引用社区评测时连同局限一起看，并用团队自己的任务复测。

### 两种思路怎么选

| 团队现状 | 优先参考 |
|----------|----------|
| 多人使用不同编程 Agent，流程内容需要保持一致 | wshobson/agents 的「单一源文件 + 适配器生成」 |
| 大家都用 Claude Code，主要问题是评审和发布缺少固定步骤 | gstack 的按角色命令 |
| 两者都有 | 先用角色命令固定流程，再考虑生成其他工具的格式 |

无论选哪种，入库的源文件都应和改 CI workflow 同级 review。团队层面的推广节奏与组织策略见 [Claude Code 与生态的深度集成](/claude-code/ecosystem-integration/)。

### 练习 4：给团队流程选一种跨工具方案

1. 列出团队成员实际使用的编程 Agent。
2. 选一条已入库的团队 Skill，例如 PR 检查单。
3. 如果只用 Claude Code，按案例 B 判断它属于想法、评审、测试还是发布角色，并补上缺失的角色入口。
4. 如果有多种工具，按案例 A 指定源格式，记录其他工具需要哪些生成步骤与校验命令。

---

## 第六部分总结自检（对应学习目标）

- [ ] 能独立写一个含 `description` 的项目 Skill 并提交 PR  
- [ ] 能说明何时只借社区包中的一个技能、不装全包  
- [ ] 能根据上表在 Skill 与 Hook 之间做选择  
- [ ] 完成至少一个练习并记录触发话术  
- [ ] 能说明团队在「一份源文件适配多端」与「按角色分工」之间该优先参考哪一种  

---

## 继续读下一章之前

社区包是否应提交到你们生产仓库的 `.claude/skills/`？默认**否**：先个人或试点项目验证，再团队 Plugin 锁定版本。

---

上一章：[社区技能目录导读](/claude-code/skill-catalog/) · 下一章：[上下文管理与多代理架构](/claude-code/context-management/)
