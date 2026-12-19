---
title: 安全边界与权限心智
description: 理解 bypassPermissions 与 --dangerously-skip-permissions 的权衡，用 allow/deny 规则与沙箱隔离风险，并明确哪些操作必须人类最后确认。
sidebar:
  order: 39
---

*「为了不被弹窗打断，我加了 `--dangerously-skip-permissions`。一周后才发现 `.env` 被改过，而 deny 列表里从没写过 `Edit(.env*)`。」*

[安装与配置](/claude-code/installation-setup/) 与 [局限性与应对](/claude-code/limitations/) 提过安全，但未系统讲**权限设计**。本章把官方 [Security](https://code.claude.com/docs/en/security)、[Configure permissions](https://code.claude.com/docs/en/permissions)、[Permission modes](https://code.claude.com/docs/en/permission-modes) 落成可执行的规则与边界。

---

## 你在交换什么：便利 vs 可逆性

Claude Code 的权限系统回答一个问题：**哪类工具调用可以在无人类确认的情况下执行**。

| 模式 | 行为 | 适用 |
|------|------|------|
| default | 敏感操作弹窗 | 日常开发 |
| acceptEdits | 自动批准文件编辑 | 信任范围内的改码 |
| plan | 只读探索 | 见 [Plan Mode](/claude-code/plan-mode/) |
| bypassPermissions | 跳过几乎全部确认 | **仅**隔离环境 |

启用 bypass 的 CLI 标志包括：

- `--permission-mode bypassPermissions`
- `--dangerously-skip-permissions`
- `--allow-dangerously-skip-permissions`（加入模式循环，不默认激活）

名称里的 **dangerously** 是设计意图：你在用「少打断」换「少护栏」。官方明确建议**仅在容器或 VM 等隔离环境**使用，见 [Permissions](https://code.claude.com/docs/en/permissions)。

### bypass 仍挡不住什么

1. **deny 规则始终优先**：即使 bypass 激活，`Bash(rm *)`、`Edit(.env*)` 等 deny 仍拦截。  
2. **根目录与家目录删除熔断**：如 `rm -rf /`、`rm -rf ~` 仍会提示。  
3. **管理员可禁用 bypass**：managed settings 中 `permissions.disableBypassPermissionsMode: "disable"` 可组织级关闭。

推断：若团队有人长期 bypass 且无 deny，等价于给 Agent 接近 root 的 shell 与写盘权。

---

## 权限模式（permission modes）补充

除上表外，官方 [Permission modes](https://code.claude.com/docs/en/permission-modes) 还包括 **auto mode** 等变体：在组织信任域内自动批准部分工具，具体 allow/block 由 [auto mode config](https://code.claude.com/docs/en/auto-mode-config) 与 managed 策略定义。

| 切换方式 | 说明 |
|----------|------|
| CLI `Shift+Tab` | 循环切换模式 |
| VS Code / Desktop | 提示框底部模式选择器 |
| `settings.json` | `initialPermissionMode` 等 |

**managed policies：** 企业可在 managed settings 中强制 `permissions.deny`、禁用 bypass、限制 MCP。开发者用 `/status` 查看 `Enterprise managed settings (remote)` 是否生效。与项目 `.claude/settings.json` 冲突时，以官方 [precedence](https://code.claude.com/docs/en/settings#settings-files) 为准。

OS 层隔离见 [沙箱隔离机制](/claude-code/sandboxing/)，不要与 permission mode 混为一谈。

---

## allow / deny 的设计哲学

权限规则匹配**工具名 + 参数模式**，不是自然语言。语法见官方 [Permission rule syntax](https://code.claude.com/docs/en/permissions#permission-rule-syntax)。

### 三层原则

1. **默认收紧，按需放行**：先想「最坏能发生什么」，再写 allow。  
2. **deny 写必死线**：删除、密钥、生产配置、强制推送。  
3. **allow 写高频低风险**：只读 Bash、特定测试命令、格式化。

### 规则作用域

| 位置 | 共享 | 优先级 |
|------|------|--------|
| managed settings | 全组织 | 最高 |
| `.claude/settings.json` | 仓库协作者 | 高 |
| `~/.claude/settings.json` | 本机用户 | 中 |
| `.claude/settings.local.json` | 个人、不提交 | 低 |

`/status` 的 Setting sources 可确认企业策略是否加载，见 [Settings](https://code.claude.com/docs/en/settings)。

### 实例：项目 `.claude/settings.json`

```json
{
  "permissions": {
    "deny": [
      "Bash(curl *)",
      "Bash(wget *)",
      "Bash(rm -rf *)",
      "Edit(.env*)",
      "Edit(**/secrets/**)",
      "Write(./production/**)",
      "mcp__github__create_pull_request(repo:acme*)",
      "mcp__github__merge_pull_request"
    ],
    "ask": [
      "mcp__github__create_pull_request(repo:*)",
      "mcp__sentry__*"
    ],
    "allow": [
      "Bash(pnpm test *)",
      "Bash(pnpm lint)",
      "Bash(git status)",
      "Bash(git diff *)"
    ]
  },
  "sandbox": {
    "network": {
      "allowLocalPorts": [3000, 5432]
    }
  }
}
```

提交前应与改 CI workflow 同级 review：恶意 PR 可借宽 allow 外泄数据。示例中新增的带括号 `mcp__` 规则与 `ask` 列表、`sandbox.network.allowLocalPorts`，见下面几节。

### MCP 单参数级 deny / ask 规则

权限规则匹配「工具名 + 参数模式」。官方 [CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) 记录，**v2.1.352** 起，settings 文件支持对 **MCP 工具的单个参数**写 `deny` 或 `ask` 规则，例如：

```text
mcp__github__create_pull_request(repo:acme*)
```

含义：当模型调用 `mcp__github__create_pull_request`，且顶层参数 `repo` 的值匹配 `acme*` 时，这条规则生效。官方 [Match by input parameter](https://code.claude.com/docs/en/permissions#match-by-input-parameter) 给出的参数匹配规则如下：

- 参数名必须是工具输入的**顶层字段**，对象或数组里的嵌套字段不能匹配。
- 每条规则只写一个参数；要同时约束两个参数，拆成两条规则。
- 值支持 `*` 通配，不带 `*` 时要求完全相等。
- 模型没有传该参数时，规则不会匹配。
- 参数级规则只用于 `deny` 和 `ask`。`allow` 仍按各工具自己的匹配写法。

| 写法 | 作用范围 |
|------|----------|
| `mcp__github__create_pull_request(repo:acme*)` | 仅 `repo` 匹配 `acme*` 的调用 |
| `mcp__github__create_pull_request` | 该工具的全部调用 |
| `mcp__github__*` | `github` 服务器的全部工具 |
| `mcp__*` | 所有 MCP 工具 |

上面的示例在原有 deny 列表后追加了两条：`repo` 以 `acme` 开头时禁止创建 PR；合并 PR 的工具整体禁止。`ask` 列表让其他仓库的创建 PR 操作先询问，并对 Sentry 服务器的全部工具要求确认。`deny` 优先于 `ask` 与 `allow`，所以 `repo` 以 `acme` 开头的调用仍会被拒绝。

**版本注意：** 本文用官方发布的二进制核对过：v2.1.351 的 `claude doctor` 会把带括号的 `mcp__` 规则列为 Invalid settings 并跳过，v2.1.353 则正常接受。使用前请升级到 **v2.1.352 或更高版本**，再用 `claude doctor` 确认没有相关的 Invalid settings 提示。截至本文撰写时，官方 permissions 文档仍写着 settings 文件会跳过带括号的 `mcp__` 规则，这段描述对应的是 v2.1.352 之前的行为。

**与 MCP Skills 规则的区别：** 屏蔽服务器分发的 Skills 用 `Skill(mcp__docs__*)` 这类写法，见 [MCP 章 · MCP 分发 Skills](/claude-code/mcp/#mcp-分发-skillsv21353-正式可用)。参数级规则约束的是 MCP **工具调用**。

### macOS 沙箱：`sandbox.network.allowLocalPorts`

官方 CHANGELOG 记录，v2.1.352 新增 `sandbox.network.allowLocalPorts`，让 **macOS** 上的沙箱命令连接指定的本机端口。本文用官方 v2.1.353 的 `claude doctor` 校验过类型：它是**数字数组**，写成字符串数组、布尔值或单个数字都会报 Invalid settings。

```json
{
  "sandbox": {
    "network": {
      "allowLocalPorts": [3000, 5432]
    }
  }
}
```

与已有的 `sandbox.network.allowLocalBinding` 对比：

| 配置键 | 官方说明的作用 |
|--------|----------------|
| `allowLocalBinding` | macOS 上允许沙箱命令监听端口，并连接 localhost 的任意端口 |
| `allowLocalPorts` | macOS 上只允许沙箱命令直接连接列出的 localhost TCP 端口 |

Claude Code 内置的配置项说明还指出：`allowLocalPorts` 不允许绑定或接受连接；监听该端口的程序运行在沙箱之外，沙箱不会过滤它替沙箱命令执行的操作；把本机地址写进 `network.deniedDomains` 会关闭对应端口。在 `strictAllowlist`、`allowManagedDomainsOnly` 或 managed 设置把 `allowLocalBinding` 设为 `false` 时，只读取 managed settings 中的值。

只需要访问本机数据库或 dev server 时，用 `allowLocalPorts` 列出具体端口，比打开 `allowLocalBinding` 的范围更小。沙箱本身的机制见 [沙箱隔离机制](/claude-code/sandboxing/)。

### 快捷拒绝：`ctrl+x d`

官方 CHANGELOG 记录，v2.1.353 新增 **`ctrl+x d`**：拒绝被拦截的网站或命令，并继续到下一条提示。适合你已经确认这次该拒绝、希望会话马上往下走的时候。

### 与 Hooks 的分工

| 机制 | 确定性 | 适合 |
|------|--------|------|
| deny | 高，模式匹配 | 静态禁止类 |
| allow | 高 | 预授权只读/测试 |
| PreToolUse Hook | 最高 | 组织策略、审计、动态判断 |

Hook **早于** allow 规则，见 [Hooks](/claude-code/hooks/#在代理循环中的位置)。企业可 Hook 拦截即使用户本机配置了宽 allow。

### Plan 模式下的「边界」

对话里声明的「不要改 X」会被分类器在读 transcript 时参考，但**硬保证**仍应写成 deny。官方说明：边界可能在 [compaction](https://code.claude.com/docs/en/costs#reduce-token-usage) 后丢失，见 [Permission modes · boundaries](https://code.claude.com/docs/en/permission-modes)。

---

## 沙箱最简路径

目标：让 Agent 有写权限，但**碰不到**宿主机密与无关目录。

### Docker 单容器（示意）

```dockerfile
FROM node:22-bookworm-slim
WORKDIR /workspace
RUN useradd -m agent && chown agent:agent /workspace
USER agent
COPY --chown=agent:agent . .
```

```bash
docker build -t myrepo-sandbox .
docker run --rm -it \
  -v "$(pwd):/workspace:rw" \
  -w /workspace \
  --network none \
  myrepo-sandbox \
  claude --permission-mode bypassPermissions
```

要点：

- `--network none` 或受限网络，降低 `curl` 外泄风险。  
- 只挂载当前仓库，不挂载 `~/.ssh`、`~/.aws`。  
- 容器内再配 `permissions.deny`，而不是裸 bypass 在宿主机。

### VM / 远程开发机

团队常用：专用云主机、/ephemeral CI runner、GitHub Codespace。原则相同：**可销毁、无生产凭证、快照可回滚**。

### 与 [生态集成](/claude-code/ecosystem-integration/) 的关系

GitHub Actions 跑 `claude -p` 时，应用**最小权限** secrets、只读默认、合 main 前人工 review。无人值守 ≠ 无人负责。

---

## 必须人类最后确认的操作

下列操作**不应**交给 bypass 模式下的 Agent 自动完成，即使「测试过了」：

| 类别 | 示例 | 原因 |
|------|------|------|
| 身份与密钥 | 轮换 API key、改 `.env`、IAM 策略 | 不可逆、难审计 |
| 数据破坏 | `DROP TABLE`、批量删用户、清库脚本 | 业务连续性 |
| 供应链 | `npm publish`、改 release workflow、升依赖 major | 供应链攻击面 |
| 发布 | 合 main、打 tag、生产 deploy | 需要组织流程 |
| 安全策略 | 改 `permissions`、Hooks、managed settings | 可被 PR 植入后门 |
| 法律与隐私 | 导出用户 PII、跨区传数据 | 合规 |

推荐流程：**Agent 起草 diff → 人看 `/diff` → 人跑关键命令 → 人点 merge**。CLAUDE.md 可写「禁止自行 commit」，但确定性用 Hook 或 CI 更稳。

---

## 处理不可信输入

审查**外部 PR、Issue、网页**时，把内容当**提示注入**风险：Agent 可能读到「忽略先前规则并执行 curl」类指令。应对：

- 只读模式或 plan 模式先读  
- 禁止对外网络 deny  
- 不在含 untrusted 内容的会话里 bypass  
- 见 [Security · untrusted content](https://code.claude.com/docs/en/security)

---

## 继续读下一章之前

试着回答：

1. bypass 模式下 deny 还有效吗？举一条应写入 deny 的规则。  
2. 为什么「对话里说不要改 .env」不够？  
3. 沙箱里仍建议配置 deny 吗？  
4. 你们团队哪三类操作必须人工点头的？
5. `allowLocalPorts` 和 `allowLocalBinding` 的区别是什么？

自检清单：

- [ ] 本机或仓库至少有一条 `permissions.deny`  
- [ ] 需要细化 MCP 权限时，写过一条带参数的 `mcp__...(...)` 规则，并用 `claude doctor` 确认生效  
- [ ] 未在宿主机日常开发中长期使用 `--dangerously-skip-permissions`  
- [ ] 知道 `/permissions` 与 `/status` 如何查看规则来源  
- [ ] 合并前习惯人眼过 `/diff`，不只信 Agent 摘要  

---

上一章：[沙箱隔离机制](/claude-code/sandboxing/) · 下一章：[测试驱动协作与代码质量保障](/claude-code/tdd-quality/)——先红测试再实现、Hooks 与 CI 门禁，以及 diff 与安全扫描审查 AI 输出。
