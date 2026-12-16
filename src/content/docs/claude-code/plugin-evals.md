---
title: Plugin Evals：测量插件是否真的生效
description: 用 claude plugin eval 以真实风格的用户 prompt 测量插件触发与相对无插件基线的分数差，并把 with 臂分数接进 CI。
sidebar:
  order: 41
---

*「skill 自己试了三次都觉得顺。装给同事之后，对方用日常说法一问，Claude 根本没选它。偶尔选中了，输出也不稳定。」*

[Plugins](/claude-code/plugins/) 解决的是打包和分发。[Skills](/claude-code/skills/) 解决的是单次任务怎么写。本章回答下一个问题：改完 description 或换了模型之后，你怎么知道插件仍然会被触发，而且比不装插件更好。

官方说明见 [Test plugins with evals](https://code.claude.com/docs/en/plugin-evals)。下文的命令、默认值和退出码对应该页在 2026-12 的说明。模型 ID、计费和限制会变，写进长期 CI 前用 `claude plugin eval --help` 再对一次。

应用代码的红绿测试见 [测试驱动与质量保障](/claude-code/tdd-quality/)。流水线里审查 PR 见 [CI/CD 与代码审查集成](/claude-code/ci-cd-integrations/)。两套门禁回答的问题不同。

---

## 先看路线

本章按依赖排列。第一次只要走完「最小路径」，看到一张带 `WITH`、`W/OUT`、`Δ` 的表。

| 你要解决的问题 | 读哪里 | 是否必读 |
| --- | --- | --- |
| 先跑通一次，看懂分数 | 最小路径 | 必读 |
| 把用例写稳 | 写用例、Grader | 要提交 suite 时读 |
| 接到 CI | CI 门禁 | 要挡回归时读 |
| 分数和体感对不上 | 失败模式、边界 | 排障时读 |
| 检验自己是否掌握机制 | 文末 15 个追问 | 自测，可后读 |

---

## 它测量什么

`claude plugin eval` 用一条接近真实用户的 prompt 跑插件，再用 Grader 判断这次 run 过不过。Grader 是一条通过或失败的检查，例如正则、某工具是否被调用，或由另一个模型按评分标准投票。

它测量行为。插件文件的语法和 schema 用 `claude plugin validate`。

一次成功的 suite 同时回答三件事：

1. **自然表述下会不会触发。** 官方文档把最常见的第一发现写成：`Δ` 接近 0，而且 `tool_used: Skill` 失败。这表示 skill 的 `description` 没能在这句 prompt 下被选中。
2. **触发之后有没有比不装插件更好。** 报告给出 `WITH`、`W/OUT` 和 `Δ = WITH − W/OUT`。两臂都是 1.0 时，通过来自模型本身。
3. **改插件或换模型之后有没有变差。** 同一套用例反复跑，才能把回归从单次手感里分离出来。

skill-creator 插件使用的 `evals/evals.json` 是另一套格式。两套工具互不读取对方的用例文件。skill-creator 适合在一次对话里迭代单个 skill。`claude plugin eval` 适合整包插件、可重复运行、可进 CI。

### 前置条件

跑之前先核对，否则会在任何 case 开始前退出，或直接产生账单：

- Claude Code **v2.1.269** 或更高。`claude --version` 查看，`claude update` 升级。该命令在 2026-09-11 随 v2.1.269 提供。
- 机器上如果装了 git，版本需 **2.31+**。更旧的 git 会让命令在 case 开始前停止。没装 git 时可以正常跑。
- 插件根目录有 `plugin.json` 或 `.claude-plugin/plugin.json`，或是官方文档中的 skills 目录插件。
- 认证与日常会话相同。每次 run，以及每个 `llm` / `baseline` Grader 的 judge 调用，都是真实模型调用，计入订阅用量或 API 账单。报告里的费用是标价估算，不等于套餐里扣掉的额度。

---

## 一次 run 里发生什么

每个 case 是 `evals/<case>/` 下的一个目录，里面有 `prompt.md` 或 `case.yaml`，以及至少一个 Grader。没有 Grader 的 case 会加载失败。

每次 run 启动一个全新的、隔离的非交互会话，只加载被测插件，从空工作目录开始，直到任务完成，或触达 `max_turns`、`timeout_seconds`。默认分别是 10 轮和 300 秒。`max_turns` 最高 200。触顶会记为 run error，通常拉低分数，所以这个上限要留余量。

会话不加载你的用户设置、`CLAUDE.md`、memory、其他 skill、其他已装插件和个人 MCP。Artifact 工具关闭。case 文件本身对被测 agent 不可见。受管策略仍然生效。

默认每个 case 每臂跑 3 次：

- **with 臂**：只加载被测插件。
- **without 臂**：不加载任何插件。

一次 run 的分数是通过的 Grader 占比，设置了 `weight` 时按权重。case 分数是各次 run 的均值。**case 通过的含义是 with 臂分数达到 `--threshold`。默认阈值是 1.0。** `Δ` 会写进报告，不参与通过判定。

成本粗算：大约 `case 数 × runs` 次带插件 run，再加上同样数量的无插件 run。每个 `llm` 或 `baseline` Grader 在每次 run 上再加三次短 judge 调用。

目录长这样：

```text
my-plugin/
├── .claude-plugin/plugin.json
├── skills/
└── evals/
    ├── commit-message/
    │   ├── prompt.md
    │   ├── graders/
    │   │   ├── skill-fired.md
    │   │   └── criteria.md
    │   └── case.yaml          # 需要 context.* 时才写
    ├── mocks/                 # 可选：套件级 MCP mock
    └── results/               # 每次运行生成，加入 .gitignore
```

`evals/` 被占用时，可以在 `plugin.json` 里写 `"experimental": {"evals": "quality/evals"}`，或用 `--eval-dir` 指定。字段名以官方 manifest 说明为准。

---

## 最小路径

在插件根目录执行。`init` 会打开交互会话，读取插件，询问好结果长什么样，提议应触发和不应触发的 prompt 与 Grader，试跑一次，再把文件写到 `evals/`。

```bash
claude plugin eval init
```

目录尚未受信时，会先问 `Trust this plugin directory?`。回答 `y` 表示允许该插件的 skills、hooks、agents 在你的机器上以你的身份运行，信任级别与 `claude --plugin-dir` 相同。只对你审查过的插件回答 `y`。

Claude 说 suite 写好之后，用 `/exit` 或 Ctrl+D 回到 shell，再跑：

```bash
claude plugin eval .
```

预期信号是一张带 `WITH`、`W/OUT`、`Δ` 的汇总表。官方文档中的示意如下。数字会随模型和用例变化：

```text
CASE        WITH  W/OUT Δ      RUNS COST    NOTES
first-case  1.00  0.33  +0.67  6    $0.41

1 case(s) · mean Δ +0.67 · 74s · $0.41
Report: /Users/you/my-plugin/evals/results/2026-09-10T17-02-11-482Z/report.html
```

读表的顺序：

1. `NOTES` 里最高权重的失败 Grader，或 with 臂的 error。
2. `tool_used: Skill` 在 with 臂是通过还是失败。失败先改 `description`，先不要改输出文案。
3. `Δ`。接近 0 时，先区分「没触发」和「触发了但结果 Grader 看不出差别」。
4. 打开 `report.html`。失败的 Grader 默认展开。`llm` Grader 还会显示 judge 的投票和它看到的证据。

报告可能还有一行 `Published:` URL。只想留在本地时加 `--no-publish`。

手写空模板、且不调用模型时：

```bash
claude plugin eval init --bare first-case
```

CI 里没有终端可回答 `init` 的问题，只能用 `--bare`。

改完一个 case 后，用下面的命令做第一眼检查。单次 run 噪声大，不能据此写结论。要宣称变好或变差，回到默认的 3 次双臂。

```bash
claude plugin eval . --case first-case --runs 1 --ablation none
```

单臂表格的列是 `SCORE` 和 `PASS%`，没有 `WITH`、`W/OUT`、`Δ`。单臂下 `tool_used: Skill` 会进入计分，所以这个绝对分数不能和双臂的 `WITH` 直接比较。

---

## 怎样写用例

### prompt.md

```markdown
---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

帮我给这次改动写一条 commit message：我把 getUser 重命名为 fetchUser，并更新了三处调用。
```

写 prompt 时遵守四条：

- 正文像用户随口说的话。不要写出 skill 名字。写出名字之后，测到的是对点名的响应，测不到自然表述下会不会被选中。
- 每次 run 从空目录开始。任务需要的事实写进 prompt 本身。`@path` 不会展开成附件。
- frontmatter 可以省略。未知键会报错。官方列出的字段包括 `name`、`tags`、`runs`、`model`、`max_turns`、`timeout_seconds`、`allowed_tools`、`disallowed_tools`、`append_system_prompt`、`env`。`runs` 取值 1 到 50，默认 3。`env` 的键必须匹配 `EVAL_[A-Z0-9_]*`，其他键会让这次 run 失败。
- 需要文件、git 状态或接续旧对话时，改用下一节的 `case.yaml`。只靠 prompt 就能完成的任务，不要先造夹具。

### 一个看过程，一个看结果

过程 Grader 回答「skill 被调用了没有」。结果 Grader 回答「产物对不对」。只有其中一个时，你无法判断失败落在触发还是落在输出。

`graders/skill-fired.md`：

```markdown
---
type: tool_used
tool: Skill
input_match: '"skill"\s*:\s*"(?:[\w-]+:)?commit-message"'
---
```

这表示至少调用了一次该 skill，包含 `plugin-name:skill-name` 这种带命名空间的形式。

`graders/criteria.md`：

```markdown
---
type: llm
---

PASS if 回复是单行 Conventional Commit 格式。
FAIL if 是散文、列表或多行内容。
```

六种 Grader 没有自定义代码类型。前四种只看 transcript 和文件，不另调用模型。后两种调用 judge。

| 类型 | 通过条件 | 费用 |
| --- | --- | --- |
| `regex` | JavaScript 正则在 target 中命中。`match: not_contains` 要求不出现，`match: "count:N"` 要求恰好 N 次。大小写写 `flags: i`。内联 `(?i)` 不支持 | 无 |
| `tool_used` | 调用次数落在 `min` 与 `max` 之间。不写 `min` 时，官方示例要求至少 1 次。断言从未调用：`min: 0` 且 `max: 0`。可用 `input_match` 过滤 | 无 |
| `tool_order` | `before` 与 `after` 都被调用，且第一个 `before` 早于第一个 `after` | 无 |
| `file_exists` | 本次 run 中 Claude **新建**的文件匹配 `path`。`exists: false` 表示没有这样的新文件。scaffold 造出的文件、只被 Edit 过的文件不算 | 无 |
| `llm` | judge 对正文里的评分标准投票，三次里至少两次 PASS | 有 |
| `baseline` | judge 认为本次 run 不差于 `baseline_file` 指向的参考 transcript，文件是 case 目录里的 `.jsonl` | 有 |

`regex` 的 `target` 与 `llm` 的 `focus` 可以是：

| 取值 | 看到的内容 |
| --- | --- |
| `last_message` | 最终回复，默认值 |
| `trace` | 逐行 JSON。引号在文本里是 `\"` |
| `files` | 本次新建文件的路径列表，不含文件内容 |
| `{ source: file, path: "out.txt" }` | 指定文件的内容 |
| `mock_calls` | 发给 mock 的调用 |

每个 Grader 还可以设 `weight` 和 `arm`。

让信号稳定的习惯：

- 长输出用 `regex` 查文件内容。`llm` 留给短输出，评分标准写成具体的 PASS 与 FAIL。
- `tool_used: Skill` 通过但 `Δ` 为负时，先怀疑 judge 把格式差异判成了退步。用 `--judge-model sonnet` 或完整模型 ID 复跑，并收紧评分标准。
- 要断言「构建或测试通过」时，让 Claude 把命令输出写进文件，再对文件打分，同时用 `tool_used` 的 `input_match` 断言命令确实执行过。

### 夹具与 Mock

只在需要 `context.*` 时写 `case.yaml`。它要求 `schema_version: "1.1"` 和 `name`。

| 字段 | 解决什么 | 风险 |
| --- | --- | --- |
| `context.scaffold_script` | 空目录里没有被测任务需要的文件或 git 状态 | 以你的身份在 agent 沙箱外执行，必须另加 `--scaffold`。环境最小，超时 120 秒。失败则该 run 记 0。它造不出会被加载的项目级 `CLAUDE.md` |
| `context.history_file` | 接续一段已有对话，prompt 作为下一轮用户输入 | 目标是路径时默认只跑 with 臂，因为官方假定录制对话已经包含插件作用。要双臂对照需 `--ablation with-without` |
| `context.add_dirs` | 挂上只读夹具目录 | 只读，不能代替 scaffold 造出的可写仓库 |

MCP mock 放在 `evals/mocks/<server>/<tool>.md`。正文是工具返回值，支持 `{{input.字段}}`。`expect:` 用来校验入参，违反时该 run 记 0 分并标记 aborted，`error` 仍为 null。`error: true` 模拟工具失败。`type: agent` 让 judge 扮演服务端，答案会随 judge 变化，把录制结果收进 `mocks/.replay/` 并入库，CI 才能重复。默认不启动真实 MCP server。

权限上，run 从不弹权限询问。`Bash`、`Write`、`Edit`、`WebFetch`、`WebSearch` 这类需要授权的工具，没授权就从会话里移除。需要它们时显式授予，例如 `--allow-tools Write Edit "Bash(npm test *)"`。授予 Bash 后，命令跑在操作系统沙箱里。target 必须写在 `--allow-tools`、`--tag`、`--json` 之前，否则路径可能被当成工具名、tag 或 JSON 输出路径。

---

## 分数为什么能说明插件有贡献

双臂对照的目的，是避免 with 臂高分被误读成插件的功劳。

双臂运行时，下面这些 Grader 在两臂都**不计入分数**，只在 with 臂显示通过或失败。报告里 `scored: false`：

- 所有 `tool: Skill` 的 `tool_used`
- `target: mock_calls` 的 `regex`，以及 `focus: mock_calls` 的 `llm`，且 mock 的 server 都是插件自己声明的
- 你标了 `arm: with-only` 的 Grader

原因是：without 臂里这个 skill 不存在，如果把「调用了 Skill」算进分数，without 臂会被拉向 0，`Δ` 会被机械抬高。

三种情况会改变这条排除规则：

- case 里每一个 Grader 都属于排除集时，改为正常计分，否则没有分数可算。
- `arm: both` 强制两臂都计分。负例「不该触发」要这样写，并配 `min: 0`、`max: 0`。
- `--ablation none` 只跑一臂，不做这套排除。所以同一 suite 的单臂绝对分数和双臂 `WITH` 可能不同。

下面三种情况默认只有 with 臂，没有 `W/OUT` 和 `Δ`：

- 传了 `--ablation none`
- `history_file` 且 target 是路径
- target 是路径，但这个 case 没找到插件。修复方式见官方文档 “the baseline arm shows no plugin”

`Δ` 只覆盖你写进 Grader 的维度。速度、token 和跨天稳定性不会自动出现在 `Δ` 里。

---

## 接到 CI

下面这条是官方文档中的 CI 示例。`--model` 与 `--judge-model` 的 ID 来自该页，写进仓库前确认你的账号仍能调用它们。固定两个模型，是为了避免模型发布被误认为插件回归。

这条命令会跳过首次信任提问，并在 runner 上以该身份执行插件代码。只在已经审查过插件内容的流水线里使用 `--trust-plugin`。

```bash
claude plugin eval . \
  --trust-plugin \
  --json results.json \
  --threshold 0.8 \
  --model claude-sonnet-5 \
  --judge-model claude-haiku-4-5 \
  --no-publish \
  --max-cost-usd 20
```

| 退出码 | 含义 |
| --- | --- |
| 0 | 每个 case 都不低于 `--threshold`，且没有其他失败 |
| 1 | case 低于阈值；case 文件加载失败；没找到 case；某次 run 无法启动；某次 run 因 API 错误结束；目录未受信且没传 `--trust-plugin`；参数非法；`--json` 结果写不出去 |
| 2 | 部分运行。触达 `--max-cost-usd`，或凭证在首轮之前就被拒绝。`results.json` 仍会写出，带 `partial: true` |
| 130 | 被中断。会留下部分结果 |
| 143 | 被终止，例如 CI 超时 |

`Δ` 只被报告，不改变退出码。HTML 报告写失败或发布失败也不改变退出码。想把 `Δ` 设成门禁，需要自己读 `cases[].aggregates.delta`。单臂或两臂不可比时，这个字段会省略。

其他会改变分数可比性的字段：

| 字段 | 怎么处理 |
| --- | --- |
| `partial: true` | 原因为 `cost_ceiling`、`interrupted` 或 `auth_failed`。不要画进趋势图 |
| `skippedPaidGraders: true` | 成本上限跳过了 judge。该 run 的分数不可比 |
| `error` 非空 | 超时等异常结束仍可能按已产出内容打分，所以非空不等于 0 分。因 API 错误结束的 run 不打分，直接记 0，命令以非 0 退出 |
| 用量或限流错误 | 该 run 不打分，记 0。suite 会跑完，且**不会**标成 `partial`。看到整体暴跌时先看 stderr 和 `error`，不要先改插件 |

`--max-cost-usd` 按标价估算，在每次 run 开始前检查。已经启动的 run 会跑完，所以实际花费可以略超上限。它限制的是这份估算。订阅用量以账户账单为准。

`-j` / `--concurrency` 取值 1 到 8，默认 1。并发会话共享你账号的限流。

runner 需要安装 Claude Code，并在环境里提供与本地相同的凭证，例如 `ANTHROPIC_API_KEY`，或 Bedrock、Google Cloud Agent Platform、Microsoft Foundry 所需的变量。每次 run 从该 shell 继承一组允许的环境变量。额外要传给插件的值，先导出为 `EVAL_*`。

仓库约定：

- `evals/` 入库。`evals/results/` 写入 `.gitignore`。
- `mocks/.replay/` 入库，保证 mock 的 agent 回复可重复。
- 每次提交都跑的快套件只放免费 Grader，并使用 `--ablation none`。
- 用 `--tag smoke` 或 `--case 'commit*'` 把常跑集合和全量集合分开。
- 换模型当作一次受控实验：同一版插件分别用旧 ID 和新 ID 各跑一遍，先看 `W/OUT` 是否一起变化。

---

## 失败时先看哪里

| 症状 | 先查什么 | 下一步 |
| --- | --- | --- |
| `Δ` 接近 0，且 `tool_used: Skill` 失败 | skill 的 `description` | 改描述，用默认 3 次双臂复跑。不要先改 skill 正文 |
| `tool_used: Skill` 通过，`Δ` 仍接近 0 | 结果 Grader 是否太粗，或题目模型本来就会 | 换成只有插件掌握的团队规范或输出结构，并收紧结果 Grader |
| `Δ` 为负 | `report.html` 里 judge 投票，或插件是否把模型带偏 | 先换更大的 `--judge-model` 并收紧评分标准。确认后退步后再改 skill |
| 同一 Grader 三次里有时过有时不过 | 翻转的是哪一种 Grader | Skill 翻转：description 处于边缘触发。`llm` 翻转：评分标准含糊或 judge 太小 |
| 分数全是 0，但文件明明生成了 | target 是否写成了 `files` | `files` 只是路径列表。内容用 `{ source: file, path: "out.txt" }` |
| `file_exists` 失败，文件却在 | 文件是谁创建的 | 只认本次 run 新建的文件。scaffold 文件或只被 Edit 的文件要改查内容，或对 `Edit` 用 `tool_used` |
| 正则对得上肉眼看到的 trace，Grader 却失败 | 默认 target 是 `last_message` | 显式写 `target: trace`，并把引号写成 `\"` |
| 退出码 1，但每个 case 都过了阈值 | stderr | 加载失败、API 错误、JSON 写失败都会是 1。`--json` 时 stderr 仍会写原因 |
| without 臂报 `Agent type '<name>' not found` | 是否双臂 | 预期行为。without 臂没有加载插件，派发插件 agent 会失败 |
| 命令立刻退出，任何 case 都没跑 | `git --version` 与 `claude --version` | git 低于 2.31，或 Claude Code 低于 v2.1.269 |

---

## 边界：什么时候不要用它做结论

评估插件等于信任该目录。suite 通过不表示插件安全。hooks 和真实 MCP server 在沙箱之外。真实 server 需要 `--allow-real-servers` 或 `--mocks off`。

它不能告诉你：

- 真实用户话术分布上的触发率。你的 prompt 覆盖不到的说法，分数里没有。
- 多轮长期使用的体验。
- 与用户已装的其他插件、`CLAUDE.md`、memory、个人 MCP、hooks 的相互干扰。隔离会话里这些都不存在。
- 插件是否安全。

线上「人们还用不用」和「每次会话多了多少上下文」用 [Measure plugin cost and usage](https://code.claude.com/docs/en/plugins/measure)：`claude plugin details <name>` 看 always-on token。这和 eval 分数是两层数据。

**适合用：** 你维护插件或对外分发 skill，需要在改 description、改正文、换模型之后给出可比较的数字。

**不适合用：** 只想检查 JSON 能不能解析，那是 `claude plugin validate`。只想在一次对话里手改一个 skill，用 skill-creator 的 `evals/evals.json`。想证明业务代码正确，用仓库自己的测试和 [CI 门禁](/claude-code/ci-cd-integrations/)，不要把插件 eval 的 `Δ` 当成产品测试。

---

## 自测：15 个追问

机制题按官方文档回答。标了「推断」的条目是基于这些机制的工程判断，文档没有写成硬性规则。

### 测量什么

**Q1. `WITH` 与 `W/OUT` 都是 1.0，`Δ` 为 0。插件没用，还是用户本来就能做好？**

看过程 Grader，两句话常常是同一结果的两侧。

- `tool_used: Skill` 通过且 `Δ` 为 0：skill 被用了，结果分数没变。题目对基础模型已经太容易，或结果 Grader 只检查了格式。
- `tool_used: Skill` 失败且 `Δ` 为 0：没触发，模型自己做对了。

后续动作不同。题目太容易时，换成团队私有规范、模型不知道的上下文，或特定产出结构，并收紧 Grader。任务并不容易、仍然没有差异时，再决定这个 skill 是否值得发布。

**Q2. 「没触发」和「触发了但结果差」，哪一个更先修？**

先修触发。没触发时，后面的质量设计都还没被执行到。触发了但 `Δ` 为负，表示插件在拉低结果，这时再修 skill 正文。官方把触发列为最常见的第一发现。

**Q3. 去掉无插件基线会失去什么？什么时候单臂就够？**

失去的是「这是不是插件的功劳」。with 臂高分可能只是模型本来就强，也无法判断新模型是否让插件变得多余。

单臂够用的场合：调试 Grader 本身；每次提交都跑、且以前已经用双臂确认过 `Δ` 的快套件；接续历史对话且 target 是路径的 case，官方默认就是单臂。

### Grader 设计

**Q4. 为什么 `tool_used: Skill` 在双臂里不计入分数？**

without 臂里这个 skill 不存在，这条检查必然失败。计入分数会把 `W/OUT` 拉向 0，把 `Δ` 抬高。所以双臂下它被排除，只在 with 臂作为指示。负例要两臂都计分，设 `arm: both`，并写 `min: 0`、`max: 0`。

**Q5. 什么时候优先免费 Grader？免费 Grader 怎样会假通过？**

优先免费 Grader 的场合：结构化事实、长输出、CI 快套件。判定每次都一样，也不增加 judge 费用。

推断：假通过通常来自查得太浅。`regex` 命中了回复里无关的位置。`input_match` 过宽。`file_exists` 只证明有新文件。`tool_order` 只比较各自的第一次匹配调用。`tool_used: Skill` 通过只说明被调用过。所以过程 Grader 和结果 Grader 要成对出现。

**Q6. 三次 run 里有时过有时不过，怎样区分随机性和 description 不稳？**

先在 `report.html` 里看翻转的是哪一个 Grader。

- 翻转的是 `tool_used: Skill`：description 处于边缘触发。改描述。把 `runs` 加大只会把这种翻转平均掉，发现不了触发不稳。
- 翻转的是 `llm`：看三次投票和证据。常见原因是评分标准模糊，或 judge 太小。换成 `--judge-model`，或把条件写成可观察的 PASS / FAIL，必要时改成 `regex`。
- 要看分布时，把该 case 的 `runs` 提高到 50 以内。

推断：同一意图再写几种说法。只在个别说法上翻转，说明 description 覆盖不住这种表述。

### 成本与迭代

**Q7. 什么时候用 `--runs 1 --ablation none`？什么时候必须回到默认？**

前者用于调 Grader、排查某一个 case、对 description 改动做第一眼验证。后者用于任何要写进结论或门禁的数字：宣称 `Δ` 变了、合并前、对比模型。官方说明单次 run 有噪声，要用默认 3 次确认。单臂与双臂的绝对分数也不能直接比，见上文排除规则。

**Q8. `--threshold` 怎样定？**

阈值只作用于 with 臂的绝对分数。默认 1.0 时，任何一次没达到满分的 case 都会让退出码变成 1，团队很快会忽略红灯。阈值过低时，真实回归留在绿构建里。

粒度要注意：1 个 Grader、3 次 run 时，case 分数只能是 0、0.33、0.67、1。此时 0.8 实际等同于要求 1.0。2 个等权 Grader 时，才允许某个 Grader 失败一次仍不低于 0.8。

推断：在已经稳定的版本上连跑几次，把线放在你观察到的分数下沿略下方。关键 case 用 `tags` 分开，单独收紧。

**Q9. 预算不够时先砍什么？**

推断，按丢失的信号从少到多：

1. 能用免费 Grader 表达的检查换成免费 Grader。日常迭代用 `--ablation none`。
2. 用 `--tag` 和 `--case` 分层。smoke 常跑，全量低频跑。
3. 换成更便宜的 judge。先确认它不会把格式差异判成退步。
4. 最后才降低 `runs` 或删除 case。关键 case 保持 3 次。`runs` 降到 1 时，噪声会盖住回归。

`--max-cost-usd` 只是花费保险丝。要省钱，先换免费 Grader 和缩小 case 集合。

### 和真实使用的距离

**Q10. 分数回答不了什么？**

真实对话里的触发率，多轮体验，与用户已有插件和记忆的相互干扰，以及插件是否安全。见上文「边界」。

**Q11. eval 分数很高，真实用户却很少用，差在哪？**

推断：差在竞争和分布。eval 会话里通常只有你这一个插件。真实环境里，skill 要和用户已经安装的 skill 一起被选择。你写的 prompt 也不等于用户的说法分布。

补这一层用使用数据。再加一批和现有 case 同分的 prompt，仍然测不到用户环境里的竞争。官方 [Measure plugin cost and usage](https://code.claude.com/docs/en/plugins/measure) 说明怎样看插件加到每次会话上的上下文成本，以及人们是否仍在使用它。

**Q12. 改完 description 后 `Δ` 上升，怎样确认增益能泛化到没参与调参的说法？**

推断，这是过拟合：

1. 把 case 分成调参集和留出集。改描述只看前者，用后者验收。
2. 同一意图写口语、简写和带噪声的几种说法。
3. 保留「不该触发」的 case，避免 description 越写越宽。
4. prompt 里不出现 skill 名字。
5. 同时看触发指示和负例，不要只看总分。

### 系统边界

**Q13. 什么时候写 `case.yaml`？`scaffold_script` 和 `mocks/` 各引入什么风险？**

只有 prompt 就够时不写。需要造文件或 git、接续对话、只读夹具，或想把整个 case 写进一个文件时才写。

`scaffold_script` 解决空目录起步。风险是它在沙箱外以你的身份运行，需要 `--scaffold`，失败记 0，而且项目级配置不会被加载。

`mocks/` 解决不想依赖真实服务，并用 `expect:` 断言插件发给服务的入参。风险是 mock 和真实服务漂移，可用 `_tools.json` 保存真实工具 schema 来缓解。`type: agent` 的答案随 judge 变化，要采纳到 `mocks/.replay/`。mock 通过不表示真实服务可用。打开真实 server 则在沙箱外运行。

**Q14. run 因超时或 API 错误结束，但部分 Grader 仍通过，怎样读？**

看 `cases[].arms.with[].error`。

- 超时一类的异常结束：官方设计是仍按已产出内容打分。`error` 非空不等于 0 分。只有 with 臂超时、without 臂正常时，更可能是插件把会话拖过了上限。
- API 错误、用量上限、限流：该 run 不打分，记 0。用量和限流不会把 suite 标成 `partial`。这是基础设施噪声，先重跑或缩小 `--case`，不要据此改插件。
- `aborted`：mock 的 `expect` 等条件被违反，记 0，`error` 为 null。这是插件发给 mock 的入参不对。
- `skippedPaidGraders`：judge 被成本上限跳过，分数不可比。

**Q15. 新模型发布后整体下降，是插件回归还是模型变了？**

控制变量，并利用双臂。CI 里固定 `--model` 与 `--judge-model`。然后：

1. 同一版插件用旧模型 ID 和新模型 ID 各跑一遍。
2. `W/OUT` 一起变：模型本身的行为变了。`W/OUT` 不变、with 臂变了：再查插件和新模型的配合。
3. `tool_used: Skill` 的通过指示下降：新模型的选择行为变了，回到 description。
4. judge 模型保持不动，避免「判官变了」被读成插件退步。

前提是你把 `Δ` 和触发指示都留下来。退出码本身只反映 with 臂是否过阈值。

---

## 继续读下一章之前

试着回答：

1. `WITH` 很高时，为什么仍要看 `Δ` 和 `tool_used: Skill`？
2. 双臂下「调用了 Skill」为什么不计入分数？负例要改哪个字段？
3. CI 退出码 0 能说明 `Δ` 为正吗？
4. 用量限流把分数打成 0 时，suite 会不会被标成 `partial`？

自检清单：

- [ ] 在插件根目录跑通过 `claude plugin eval init` 和 `claude plugin eval .`，并打开过 `report.html`
- [ ] 至少一个 case 同时有过程 Grader 和结果 Grader，prompt 里没有 skill 名字
- [ ] 知道默认阈值 1.0 只看 with 臂，`Δ` 不改变退出码
- [ ] `evals/results/` 已忽略，快套件使用免费 Grader
- [ ] 给 CI 加 `--trust-plugin` 之前，已经审查过插件会执行的代码

---

上一章：[测试驱动与质量保障](/claude-code/tdd-quality/) · 下一章：[团队与组织级落地](/claude-code/team-organization/)
