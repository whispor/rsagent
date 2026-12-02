# 行动清单 · rsagent

> **这是什么**：旁观评审专家给出的**可执行改进清单**。它不是项目契约（契约见
> [STABILITY.md](../STABILITY.md)），而是一份「按性价比排序、每条都写清了改哪里、
> 怎么验」的工作队列。
>
> **给执行智能体**：每轮开工前读一次本文件，按 §2 的顺序取任务。**做完一条就把该条的
> `状态` 从 `待办` 改成 `已完成 (commit)`**，并把验收证据（命令 + 结果）贴在条目末尾。
> 不要一次吞多条——每条独立提交，独立过门禁。
>
> **评审基线**：`dd112e9`（2026-11-19）。本文件由评审方维护；执行方只更新「状态/证据」，
> 不改写「问题/方案/验收」——若认为某条判断有误，请在条目下追加 `> 异议：…` 并说明，
> 由评审方复核后修订。

---

## 1. 当前状态快照（评审方实测）

| 门禁 | 结果 |
| --- | --- |
| `cargo fmt --all --check` | ✅ 干净 |
| `cargo clippy --workspace --all-targets --locked -- -D warnings` | ✅ 0 警告 |
| `cargo test --workspace --locked` | ✅ **305 通过 / 0 失败**（@ `695a73e`，工作区干净） |
| `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked` | ✅ 0 告警 |

> **本表在 `fe411cf` 上测得 297；2026-11-27 的 H1（`91b8580`）新增两个 E2E 测试，故重跑四道门禁，
> 结果 299 通过 / 0 失败。** 2026-11-26 的 G1/G2（`bb94eb4`/`4912b27`）**只改 `AGENTS.md`**，
> 代码基线未动，故那两轮**未重跑四道门禁**——同一提交的结果仍然成立（§5 双基线）。
> **但按修正后的规则另跑了文档相关测试**：`cargo test --locked -p rsagent --test docs`
> → ✅ **2 passed / 0 failed**（`every_relative_markdown_link_resolves`、
> `the_public_api_table_matches_the_crate_roots`）。**文档改动也能让测试变红**，故不能一条都不跑。
>
> **2026-11-28 的 J/K 轮（`1be7fdd` / `e73670c` / `4f60c97`）新增 5 个测试（J1a + J2×2 + J5×2），
> 故重跑四道门禁：304 通过 / 0 失败。** 本轮同时改了契约文档（`EXTENSIBILITY.md` / `README.md` /
> `CHANGELOG.md`），故按双基线规则另跑 `cargo test -p rsagent --test docs` → ✅ 2 passed。
>
> **2026-12-02 的收尾轮（`7d86b82` = K3、`695a73e` = J1b）新增 1 个测试（J1b），故重跑四道门禁：
> 305 通过 / 0 失败。** K3 改了契约文档（`EXTENSIBILITY.md`），故另跑
> `cargo test -p rsagent --test docs` → ✅ 2 passed。

**已修复（评审方逐条核实）**：

- **H1–H7 + M16/M17**（9 条）：`3b22d5f`、`e939f87`、`c8f6351`、`73fb63b`。
- **A1 + A2 + A3**：`cf67bf8`、`9029cc3`、`e1906b5`。测试数 243 → 251。
- **A4 + A5**：`ab178bc`、`75eb483`。测试数 251 → 254。
- **B1 + B2 + B3**：`c427a3b`、`792a768`、`bd294ff`。测试数 254 → 261。
- **B4 + B5**：`2823117`、`68f7a8a`。测试数 261 → 267。
- **D1 + D2**：`9506b4a`、`d7919c2`。测试数 267 → 276。
- **D7 + D8 + D9**：`a326913`、`9b53edb`、`466515d`。测试数 276 → 278。
- **D3**：`3270e5b`。测试数 278 → 279。
- **D4**：`a27c91c`（只改 CI + 新增 `deny.toml`）。
- **E1–E7 + D5**：`95a6ed0`、`cbaba0f`、`19e81d1`、`d1b22a5`、`efe3758`、`9b7fb16`、
  `0f6c562`。测试数 279 → **289**。
- **🆕 安全修复**：`24106d4` 把 `url` 2.5.8 → 2.5.9，修 RUSTSEC-2026-0592
  （见下方里程碑六）。
- **C1 + C2 + F1 + F2**：`d632905`、`9ca215a`、`0a4ed7b`、`fe411cf`。测试数 289 → **297**。
- **G1**：`bb94eb4`（**只改 `AGENTS.md`**；代码基线未变，故该轮**未重跑门禁**——见 §5 双基线）。
- **G2**：`4912b27`（**只改 `AGENTS.md`**，采用方案 (a)：删掉全称断言、只留例子）。
- **H1**：`91b8580`（`--cwd`/`--verbose` 的 E2E 覆盖，测试数 297 → **299**）。
- **I1**：`e0406bf`（**只改 `docs/tool-call-journey.html`**：第 6 步错误语义说反、第 3 步顺序
  写反；**未改代码**）。**评审方已核实**（2026-11-27）：三处改动逐句对上代码；
  **执行方另发现并修正了 I1 未提的第三处**（「发出」chips 的顺序）——**评审方原文「顺序不影响
  可观察事件」有误，见 §8.8**。
- **🎉 A 组 5/5、B 组 5/5、D 组 9/9、E 组 7/7、C1 + C2、F1 + F2、G1、G2、H1、I1 全部完成。**
- **✅ J1a**：`the_anthropic_flag_names_its_own_env_var`（`1be7fdd`）——锁「选对变量」，含负面
  断言 `!stderr.contains("OPENAI_API_KEY")`。**✅ J1b**：`the_no_bash_flag_drops_bash_from_the_tool_list`
  （`695a73e`）——含阴性控件（不加 `--no-bash` 时列表里有 `bash`）。**J1c 未做**（评审方标注
  「建议不做」：库层两态已有测试，缺的只是 4 行映射）。见 §8.9。
- **✅ J2**：`build_request_body` 的 `temperature` / `max_tokens` 两条单测（`1be7fdd`），A/B 验证。
  见 §8.9。
- **✅ J3**：README 补上 OpenAI 那一半（`e73670c`，只改文档，未动代码）。见 §8.9。
- **✅ J4**：`Model.reasoning` 文档注释写明 informational（`e73670c`）。见 §8.9。
- **✅ J5**：`tools add` / `remove` 保留注释的两条对称测试（`1be7fdd`），A/B 验证。见 §8.9。
- **✅ J6**：原则折进 **D9**（`e73670c`；**未加 D17**，以免 `D1–D16` 这类范围陈述立刻过期）。见 §8.9。
- **✅ K1**：`docs/EXTENSIBILITY.md` §8 的 PR 清单新增一条「承诺由什么强制」（`e73670c`）。见 §8.10。
- **✅ K1b**：§8.1 显式清单（`e73670c`；**后经 K3 收窄为「结构性无法验证的部分」**）。见 §8.10。
- **✅ K2**：`exclude = ["tests/docs.rs"]` + CI `package` job（`4f60c97`）。见 §8.10。
- **✅ K3**：§8.1 拆表——只保留**结构性**无法验证的部分，工项状态指向 ACTIONS.md（`7d86b82`）。见 §8.10。

**综合评分 9.99 / 10**（**A–K 组全部条目已完成并核实**；J/K 组为回归保护缺口与文档 / 一致性项，
K1 / K1b 是评审方对自己产出方式的收敛，均不构成扣分项。未给满分的原因见
[REVIEW.md §2](REVIEW.md)：`docs/*.html` 两页不受门禁保护——**而 I1 证明它们确实会漂移**——
且项目没有覆盖率度量；**K1b + K3 已把该缺口显式声明出来**）。

> **评审方已独立复跑本表两次**：2026-11-27（`91b8580`）fmt 干净 · clippy 0 警告 ·
> **test 299 / 299** · doc 0 告警；2026-11-30（`4f60c97`）fmt 干净 · clippy 0 警告 ·
> **test 304 / 304**（28+69+2+125+36+7+2+7+20+3+1+2+2）· doc 0 告警——
> **两次都与执行方自报的数字一致**。

**护栏复核**：无新增依赖声明、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。✅

**🏁 里程碑一（已达成）**：「会静默给错结果」与「会永久卡住」两类缺陷已全部清空。

**🏁 里程碑二（已达成）**：**契约性行为有了端到端回归保护**（D1/D2）。

**🏁 里程碑三（已达成）**：**契约文档本身不再能悄悄漂移**（D7 双向校验 + D8 链接检查）。

**🏁 里程碑四（已达成）**：**测试不再有「因错误原因通过」的**（D3）。

**🏁 里程碑五（本轮达成）**：**CI 从「只跑四道门禁」变成一道真正的防线**。D4 补齐六项：
`permissions: contents: read`、actions **按 SHA 固定**、每个 job 的 `timeout-minutes: 30`
（注释直接引用 H4——**「子进程攥着管道」正是它要防的挂死**）、`concurrency` 取消过期运行、
`audit` job 跑 `cargo-deny check advisories`、以及**新增 `examples` job 真正运行 README
宣传的 4 个示例**（此前 CI 只编译它们）。

**🏁 里程碑六（本轮达成）**：**D4 的 `audit` job 在几天内就抓到并修掉了一个真实漏洞。**
`24106d4` 把 `url` 2.5.8 → 2.5.9，修 **RUSTSEC-2026-0592**：

> `url` 2.5.8 的 `Url::origin()` 对嵌套 `blob:` URL **无深度限制地递归**，构造的 URL 可
> **栈溢出并 abort 进程——`catch_unwind` 抓不到**。

`url` 是**间接依赖**（经 `reqwest`/`tower-http`），没有 D4 的审计 job，**这条不会有人知道**。
**这是「把规则从文档搬进 CI」这一思路迄今最有力的回报**——它不是预防假想问题，而是
**在真实时间线上拦下了一个能 abort 进程的崩溃**。

执行方的处理也到位：发现 `cargo update -p url` 因本地索引陈旧**仍停在 2.5.8**，
改为**固定精确版本**；并核实只有 `url` 与其 `form_urlencoded` 移动。

> ⚠️ **评审方流程提醒**：执行方此前数轮有**未提交的 WIP**（B1、B4、D8），评审方会对其做
> **预审**以便反馈在提交前到位，并**按已提交状态**复核、**不触碰工作区**。
> 本轮工作区干净，是一次无污染的完整复核。

**环境注意（非项目缺陷）**：本机 Windows + MSVC 14.44 下 dev profile 的 `-Z7` 会让
`ring` 编译失败（`D8050`），加 `CARGO_PROFILE_DEV_DEBUG=0` 可绕过；CI 不受影响。

---

## 1.5 ✅ 项目负责人已决策（2026-11-23）——以下两项可开工

> **决策已下，不再是「待讨论」。** 执行方**直接照选定方案实施**即可；完整论证见 §2 的 C1 / C2。
> 两条都**不阻塞**其他工作。

### 决策一 · C1 → **选定 (c)：只读命令不启动进程**

**背景**：项目 `rsagent.toml` 可声明 `local` / `mcp-stdio` / `skill` 来源，它们**在任何审批
之前**就会被启动。`git clone && rsagent --list-tools` 会执行仓库声明的任意命令。

**已选定**：**(c) 只读命令不启动进程。** `--list-tools` / `rsagent tools list` /
`rsagent tools doctor` **不执行** `install()`，只读配置、**不 spawn** 任何进程。

**执行方要点**（**2026-11-24 评审方回读代码后细化，见下方「已核实的实现约束」**）：
- 这三个命令改为**纯读配置**：列出将装配的来源与工具（工具名可从配置推导；`local`/`mcp-stdio`
  的工具名需要 `--describe`/`tools/list`，**因此这两个命令对这类来源只报「未启动，工具名未知」**，
  并在输出里**明说原因**——不要静默留空）。
- `tools doctor` 的「健康」语义随之调整：对**未启动**的来源报「未检查（只读模式）」，
  **且不计为问题**（否则 D4 的退出码逻辑会把只读命令变成恒红）。
- **`--trust-project`（选项 b）不在本次范围内**，留到有真实需求时再议。
- 文档同步：README 的「信任边界」与「Managing tool sources」两节要写明这一行为差异。

**已核实的实现约束（评审方 2026-11-24 回读代码）——这两条能省掉返工**：

1. **只需处理 6 种 kind 里的 3 种。** `build_source`（`crates/rsagent/src/main.rs:849`）
   里「构造即启动」只发生在三种来源：

   | kind | 构造时是否触达外部 | 只读模式下 |
   | --- | --- | --- |
   | `builtin` | 否 | **照常装配** |
   | `skill` | 否——`SkillSource::new` 只读 `SKILL.md` + `skill.toml` | **照常装配** |
   | `web` | 否——`WebSource::new` 只建 `reqwest::Client`，不发请求 | **照常装配** |
   | `local` | **是**——`LocalSource::new` 跑 `command --describe` | **只报声明** |
   | `mcp-stdio` | **是**——`McpStdioSource::new` spawn 服务端 | **只报声明** |
   | `mcp-http` | **是**——`McpHttpSource::new` 发 `initialize` 请求 | **只报声明** |

   即**只有 `local`/`mcp-stdio`/`mcp-http` 需要「声明态」**，另三种可原样装配——这把改动
   面从「所有来源」缩到「三种」，也解释了为什么 `skill` 的文档强调「自描述、无需运行」。

2. **不要用 `spawn: bool` 参数——项目 lint 禁止布尔参数。** `Cargo.toml` 的
   `[workspace.lints]` 开了 `fn_params_excessive_bools`，且 `AGENTS.md` 明确写
   「Boolean parameters are not allowed (`max-fn-params-bools = 0`); take an enum instead」。
   给 `build_catalog`/`build_source` 加模式时应取一个**二值 enum**（如
   `SourceMode::{Assemble, DeclaredOnly}`），否则 CI 的 `clippy -D warnings` 会红。
   *（这与 D15 用 `Permission` 而非布尔的做法一致——本项目的一贯风格。）*

**验收**：在含 `local` 来源的仓库里跑 `--list-tools` / `tools list` / `tools doctor`，
**断言声明的程序没有被执行**（例如让 `command` 指向一个会写文件的脚本，断言该文件**未**出现）。
**再加一条**：断言 `builtin`/`skill`/`web` 三种来源在只读模式下**仍照常列出其工具**——
避免实现时「一刀切全部跳过」，那会白白丢掉本来拿得到的信息。

### 决策二 · C2 → **选定 (b)：每 5 轮最多一条蒸馏笔记**

**背景**：每次上下文裁剪都追加一条 `[compacted]` 笔记；该笔记**下一轮进入 system prompt**、
**增大**预算占用，可能形成「裁剪 → 写笔记 → prompt 变大 → 再裁剪」的软回路。

**已选定**：**(b) 每 5 轮最多一条**（N=5）。

**执行方要点**：
- 在 `agent.rs` 的压缩路径上加一个**轮次计数器**，距上次写蒸馏笔记不足 5 轮时**跳过写入**。
- **不要**改 `distill_messages` 的内容与格式，也**不要**动 `Memory` 的存储约定（D16）——
  本条只加**频率门**。
- 计数器是**每会话**状态（不持久化）；进程重启后重新计数即可，不必写进会话文件。
- 文档同步：README 的 Memory 节说明「蒸馏笔记每 5 轮最多一条」。

**验收**：新增测试：连续触发 6 次裁剪 → 断言 `[compacted]` 笔记**只增加了 1 条**（不是 6 条）。

### 另：复评频率 → **已改为每 4 小时**

原为每约 30 分钟；稳定期空跑过多，已按负责人要求改为**每 4 小时**（2026-11-23 生效）。

### 📋 可直接粘贴给执行方的工单（C1 + C2）

> **为什么要这一段**：项目自 2026-11-24 完成 E 组后已闲置，**队列只剩 C1 + C2，且都已决策**。
> 执行方按既定工作流**只在对话中被要求时才动手**——所以缺的不是分析，是**一个指令**。
> 下面这段可**原样复制**给执行方；它自包含，不需要它再回来读本文件。

```text
请按 docs/ACTIONS.md §1.5 的「决策一」和「决策二」实现 C1 与 C2 两条。
两条都已由项目负责人拍板，执行要点与验收标准都在那一节里，照做即可。要点重述：

【C1】只读命令不启动进程
- 目标：`--list-tools` / `rsagent tools list` / `rsagent tools doctor` 只读配置，不 spawn
  任何进程、不发任何请求。
- 已核实：6 种 kind 里只有 local / mcp-stdio / mcp-http 在构造时会触达外部
  （local 跑 `--describe`、mcp-stdio spawn 服务端、mcp-http 发 initialize）。
  builtin / skill / web 构造时**不触达外部**，只读模式下**应照常装配并列出工具**，
  不要一刀切全部跳过。
- 不要用 `spawn: bool` 参数——项目 lint 禁止布尔参数（AGENTS.md 明写要改用 enum）。
  取一个二值 enum（如 `SourceMode::{Assemble, DeclaredOnly}`）。
- `tools doctor` 对未启动的来源报「未检查（只读模式）」，**且不计为问题**——
  否则会与 D4 的退出码逻辑打架，让只读命令恒红。
- 验收：① 让某个 local 来源的 `command` 指向一个会写文件的脚本，跑三个只读命令后
  断言该文件**未**出现；② 断言 builtin/skill/web 三种来源在只读模式下**仍列出工具**。

【C2】蒸馏笔记每 5 轮最多一条
- 在 agent.rs 的压缩路径加轮次计数器，距上次写蒸馏笔记不足 5 轮则跳过写入。
- **只加频率门**：不改 distill_messages 的内容与格式，不动 Memory 的存储约定（D16）。
  计数器是每会话状态，不持久化。
- 验收：连续触发 6 次裁剪 → 断言 `[compacted]` 笔记**只增加 1 条**。

【通用】过四道门禁（本机 Windows 需 `CARGO_PROFILE_DEV_DEBUG=0`）；README 的「信任边界」
与「Managing tool sources」两节、以及 Memory 节要同步；CHANGELOG 各记一条。
做完把 docs/ACTIONS.md 里 C1/C2 的状态改为「已完成 (<commit>)」并附验收证据。
```

---

## 2. 任务队列（按性价比排序，从上往下做）

> **性价比 = 影响 ÷ 成本**。A 组是「小改动、直接修好一个真实故障」，优先做。

### A 组 · 小改动高收益（建议优先，每条约 0.5–1 天）

---

#### A1 · 非内置工具补 `permission()`，修好 `--allow` 语义

- **状态**：已完成 (cf67bf8)
- **成本**：约 0.5 天 · **影响**：高（安全 + 可用性）
- **问题（已验证）**：`crates/rsagent-agent/src/sources/` 下 5 个 `impl Tool`
  （`local.rs:171`、`skill.rs:264`、`web.rs:243`、`mcp_stdio.rs:495`、`mcp_http.rs:452`）
  **都没有覆盖 `permission()`**，全部落到 `tool.rs:264` 的默认值 `Permission::Exec`。
  后果有两面，且**方向相反**：
  1. `--allow network` **放行不了** `webfetch` 之外的 `web` / `mcp-http` 工具——它们被标成
     `exec`，用户以为放行了网络，实际每次仍被问；
  2. `--allow exec` 却会**自动批准**带 `Authorization` 头的 HTTP 调用。`Exec` 比 `Network`
     宽松，这与 D15「默认取最严」的意图正好相反。
  3. `rsagent tools list` 把网络工具显示成 `[exec]`，误导用户。
- **方案**：
  - `WebTool`、`McpHttpTool`、`McpStdioTool` → `Permission::Network`；
  - `LocalTool`、`SkillTool` → `Permission::Exec`（子进程，语义正确）；
  - 在 `crates/rsagent-agent/tests/tool_conformance.rs` 加一条断言：
    **任何 `requires_approval() == true` 的非内置工具必须显式实现 `permission()`**。
    由于这些工具在 `sources/` 里、不在 `builtin_tools()` 中，该测试需直接构造各来源
    或用一个小型「注册表」列出「必须显式分类」的类型。
  - 更省的做法（若上面太重）：在 `tool.rs` 的 `permission()` 文档里写明默认值是 `Exec`，
    并给这 5 个 `impl` 各加 1 行显式覆盖；一致性由新增单测覆盖。
- **验收**：
  ```bash
  cargo test --workspace --locked
  # 新增测试至少覆盖：web/mcp-http 工具 permission() == Network
  #                    local/skill 工具 permission() == Exec
  ```
  再手工确认 `rsagent tools list` 对 `web` 来源显示 `[network]`。
- **关联**：D15、`docs/EXTENSIBILITY.md` §2.4 不变量 #4。

```
- 状态：已完成 (cf67bf8)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 248 通过 / 0 失败（较上轮 +5）
  - cargo doc ...                    → 0 告警
  - 新增测试：a_web_tool_is_a_network_call、an_mcp_http_tool_is_a_network_call、
    an_mcp_stdio_tool_is_a_network_call、a_local_tool_is_an_exec_call、
    a_skill_tool_is_an_exec_call
- 文档同步：CHANGELOG.md
```

---

#### A2 · `record_success` 加状态判断，修好并发下的熔断器语义

- **状态**：已完成 (9029cc3)
- **成本**：约 0.5 天 · **影响**：中高（长会话可靠性）
- **问题（已验证）**：`crates/rsagent-agent/src/breaker.rs:145-151` 的 `record_success`
  **无条件**把状态置 `Closed`、清零 `failures`。两个后果：
  1. 并发来源（`web`、`mcp-http`、`skill` 都非 sequential）里，一个**在跳闸前发出**的
     请求晚到成功，会把刚跳闸的熔断器**立刻关掉**，隔离失效。
  2. `HalfOpen` 下 `allows()` 恒返回 `false`（`breaker.rs:128`），而只有
     `record_success` / `record_failure` 能离开该状态。若探测 future 被丢弃
     （`CancelToken` / turn 结束 / 任务 abort），**熔断器永久卡在 `HalfOpen`**，
     该来源从此不可用。
- **方案**：
  - `record_success` 只在 `Closed` / `HalfOpen` 时重置；若当前是 `Open`，**忽略**这次成功
    （它属于跳闸前的旧请求）。
  - 给 `HalfOpen` 探测加 **deadline**：`Inner` 记 `probe_started_at: Option<Instant>`，
    `effective()` 在 `HalfOpen` 且 `now - probe_started > probe_timeout` 时回到 `Open`
    （并刷新 `opened_at`），使来源能自愈。
  - 保持「时间从外部传入」的既有约定（`breaker.rs` 模块文档），**不要**在内部读
    `Instant::now()`——这样测试仍可确定性推演。
- **验收**：
  ```bash
  cargo test --workspace --locked
  ```
  新增单测：
  - `a_late_success_does_not_close_an_open_breaker`
  - `a_dropped_probe_returns_the_breaker_to_open`（推进时间越过 probe deadline 后
    `allows()` 再次有机会）
- **注意**：这条**不能**用 `#[allow]` 绕过任何 lint；用 `#[expect(..., reason = "…")]`。

```
- 状态：已完成 (9029cc3)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 250 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
  - 新增测试：a_late_success_does_not_close_an_open_breaker、
    a_dropped_probe_returns_the_breaker_to_open
- 文档同步：CHANGELOG.md
- 说明：探测 deadline 复用 `cooldown`（未新增 `BreakerPolicy` 字段），保持「时间从外部传入」约定。
```

---

#### A3 · `read_file` 与 `edit_file` 的 CRLF 一致性

- **状态**：已完成 (e1906b5) —— *评审方补标：执行方提交了修复但漏改此状态行*
- **成本**：约 0.5 天 · **影响**：中（Windows 仓库上的必然失败）
- **问题**：`read_file`（`tools.rs:157`）用 `data.lines()`，`lines()` 会**吃掉行尾的
  `\r`**；`edit_file` 做的是**精确子串匹配**。于是模型在 CRLF 文件上「读出来 → 原样贴回
  `old_string`」时，`old_string` 里没有 `\r` 而文件里有 → 必然 `old_string not found`。
  这是 Windows 仓库上最常见的编辑失败。
- **方案（二选一，推荐前者）**：
  - **(a) 读时保留 `\r`**：`read_file` 改用 `split_inclusive('\n')`（或按 `\n` 切后不
    去 `\r`），让读出的内容与磁盘逐字节一致。行号前缀逻辑不变。
  - **(b) 编辑时归一化**：`edit_file` 匹配前把「文件内容」和「`old_string`」的换行都归一到
    `\n` 再比对，写回时保留原文件的换行风格。
  - (a) 更省且更符合「读什么就是什么」，但会让输出里出现不可见的 `\r`（终端显示无碍）。
- **验收**：
  ```bash
  cargo test --workspace --locked
  ```
  新增单测：写一个含 `\r\n` 的文件 → `read_file` 取出的片段作为 `old_string` 传给
  `edit_file` → **编辑成功**。
- **关联**：M14。

```
- 状态：已完成 (e1906b5)  [评审方核实并补录]
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 251 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
  - 新增测试：read_file_output_edits_a_crlf_file（agent_loop.rs）
  - 实现：read_file 改用 split_inclusive('\n') + strip_suffix('\n')，保留 '\r'
- 文档同步：CHANGELOG.md、README.md
- 评审方注：选了建议中的方案 (a)「读时保留 \r」，与首选一致；且带端到端测试
  而非仅单元断言。核实方式：`git show e1906b5 -- crates/rsagent-agent/src/tools.rs`
  与回读当前源码。
```

---

#### A4 · `--print` 下把 thinking 增量从 stdout 移到 stderr

- **状态**：已完成 (ab178bc)
- **成本**：约 0.25 天 · **影响**：中（污染重定向输出）
- **问题**：`--print --thinking high "…" > answer.md` 会把**推理文本**一起写进
  `answer.md`。`--json` 模式已隔离，但 `--print` 的默认渲染没有。
- **方案**：`render.rs` 里 thinking 增量走 `eprint!`（或仅在 TTY 时走 stdout）；
  `--json` 的既有行为不变。保持「stdout 只放最终答案」这一机器契约。
- **验收**：
  ```bash
  cargo run -p rsagent -- --faux --print "hi" > out.txt
  # out.txt 中不含 thinking 文本
  ```
  加一个 CLI 测试断言 stdout 与 stderr 的分工。
- **关联**：M12。

```
- 状态：已完成 (ab178bc)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 252 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
  - 新增测试：print_sends_reasoning_to_stderr_not_stdout
- 文档同步：CHANGELOG.md / README.md
- 说明：`--faux --print --thinking <level>` 现在会先输出一个推理块，使该分工可被真实断言。
```

---

#### A5 · `tools doctor` 对坏配置 / 不健康来源返回非零

- **状态**：已完成 (75eb483)
- **成本**：约 0.25 天 · **影响**：中（CI gate 承诺）
- **问题**：README 把 `rsagent tools doctor` 描述为「a CI gate」，但它对**配置解析失败**
  和 `SourceHealth::Unhealthy` 的来源仍退 `0`。CI 里它永远绿。
- **方案**：doctor 汇总所有问题，有任一问题即 `exit(1)`；`--json` 模式下同时给出机器可读的
  汇总。保持 `tools list` 的退出码语义不变（它是展示，不是检查）。
- **验收**：
  ```bash
  # 用一个声明了不存在程序的 rsagent.toml 跑 doctor，期望 exit 1
  ```
  加 CLI 测试覆盖「健康 → 0」「不健康 → 1」。
- **关联**：M13。

```
- 状态：已完成 (75eb483)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 254 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
  - 新增测试：tools_doctor_fails_on_a_broken_config、tools_doctor_fails_on_an_unhealthy_source
- 文档同步：CHANGELOG.md
- 说明：退出码沿用 `tools` 子命令的既有约定（非零 = 2，经 `tools::run` 的通用错误出口），
  而非字面 `exit(1)`；README 承诺的只是「non-zero」，`tools list` 的语义未变。
  `--json` 对 `tools` 子命令不可达（`--json` 非 global 且要求 `--print`），故未加 JSON 汇总。
```

---

### B 组 · 中等改动（A 组做完后，每条约 1–2 天）

---

#### B1 · MCP JSON-RPC 关联：区分请求方向 + 分页上限

- **状态**：已完成 (c427a3b)
- **成本**：约 1.5 天 · **影响**：中高
- **问题（已验证）**：
  1. `mcp_stdio.rs:222` 与 `mcp_http.rs:283` 只按 `id` 匹配。JSON-RPC 里 **server→client
     的请求也带 `id`**，会被误判成「对本次请求的响应」。若 id 撞号，`tools/call` 拿到
     `null` → `parse_call_result` 返回**空成功**，模型在空结果上继续，错误被静默吞掉。
  2. `tools/list` 的分页游标（`mcp_stdio.rs:189`、`mcp_http.rs:149`）**无上限**。服务器
     返回恒定 `nextCursor` 会**无限循环**（加载期挂死）。
- **方案**：
  - 关联时要求消息**是响应**：`id` 匹配 **且** 没有 `method` 字段（有 `method` = 请求，
    应走通知/请求处理路径，或至少跳过）。
  - `tools/list` 加游标上限（如 100 页）并在超限时报错，避免加载期死循环。
  - 可选但推荐：记录并忽略 server→client 请求（或在日志里可见），不要静默丢弃。
- **验收**：
  ```bash
  cargo test --workspace --locked
  ```
  新增测试：mock server 先发一个**同 id 的请求**再发真正的响应 → 断言客户端取到的是响应
  而非请求；`tools/list` 恒定游标 → 断言在有界时间内报错而非挂死。
- **关联**：M9。

```
- 状态：已完成 (c427a3b)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 258 通过 / 0 失败（较上轮 +4）
  - cargo doc ...                    → 0 告警
  - 新增测试：a_same_id_server_request_is_not_taken_as_the_response（stdio）、
    a_same_id_server_request_in_the_stream_is_not_the_response（http）、
    a_constant_cursor_is_refused_rather_than_looping_forever（stdio + http 各一）
- 实现：
  - 两份文件各加 `const MAX_TOOL_PAGES: usize = 100;`，`loop` 改 `for _ in 0..MAX_TOOL_PAGES`，
    无游标 `return Ok(tools)`，耗尽则报错（`… returned more than 100 pages of tools`）。
  - `mcp_stdio::request()` 与 `mcp_http::find_event_response()`：跳过带 `method` 的消息
    （请求/通知），继续等真正的响应——同一连接上响应可能在后。
  - `mcp_http::read_result()`：裸 JSON body 带 `method` → `CallError::Transport` 并报错
    （body 只有一个对象，无流可继续扫；注释已写明为何归 Transport 而非 Protocol）。
- 文档同步：CHANGELOG.md（Fixed）、两处模块级文档（Wire format / Session）
- 未做（评审方标注为可选）：server→client 请求的日志可见性。MCP 传输层当前没有日志通道，
  为一条「合规服务器不会触发」的路径新引入一个通道，违背北极星①④，故未加。
```

> **评审方核实（2026-11-19 18:19，已提交状态 `c427a3b`）——✅ 通过**
>
> 提交版本与评审方 17:49 的预审一致，逐条核实：
> - `MAX_TOOL_PAGES = 100`，`loop` 改 `for`，无游标 `return Ok(tools)`，耗尽报错。
> - `mcp_stdio::request()` 与 `mcp_http::find_event_response()` 都**跳过**带 `method` 的
>   消息（而非报错），继续等待真正的响应——这比「报错退出」更好，因为同一连接上真正的
>   响应可能还在后面。
> - `mcp_http::read_result()` 对裸 JSON body 中带 `method` 的消息报错，这是唯一可行的选择
>   （body 只有一个对象，没有流可继续扫）。
> - 4 个测试对准原问题（同 id 的诱饵请求 + 恒定游标），**已提交状态实测 258 通过 / 0 失败**。
>
> **两条建议的处理**：
> 1. ✅ **已采纳**：`read_result()` 的注释已写明为何归 `Transport` 而非 `Protocol`——
>    正是评审方要的「把判断理由写下来」。
> 2. ❌ **未采纳，但理由充分**：server→client 请求不加日志。执行方说明「MCP 传输层当前
>    没有日志通道，为一条合规服务器不会触发的路径新引入通道，违背北极星①④」。
>    **评审方接受这个理由**——它正确地用最小化否决了一个「顺手加」的建议。若将来 MCP
>    层因别的原因需要日志通道，再顺手带上即可。
>
> 评审方注：这是本轮**建议被有理有据地拒绝**的一个正面例子，说明执行方在按北极星判断，
> 而不是机械照做。

---

#### B2 · `mcp-http` 先按 HTTP 状态码分类，再看 body

- **状态**：已完成 (792a768)
- **成本**：约 0.5 天 · **影响**：中
- **问题（已验证）**：`mcp_http.rs:201-243` 先读 body、再解析，**非 2xx 的 body 若带
  JSON-RPC `error`** 会被判成 `CallError::Protocol` → 调用方 `record_success()` →
  **来源永不隔离**。网关 429 / 5xx 是常态，等于熔断器对 HTTP 来源基本失效。
- **方案**：拿到 `status` 后先分类：
  - 非 2xx → `CallError::Transport`（连接类，喂熔断器），body 仅作诊断；
  - 2xx → 再按 content-type 解析（SSE / JSON）。
  保持 D9「有 HTTP 应答即证明可达」的精神**但**修正：4xx/5xx 说明端点**不能正常服务**，
  对网关类故障应按连接类处理。若担心模型传参导致 400 误伤，可只把 **429 / 5xx** 判连接类，
  4xx 仍判业务失败——**推荐这个折中**。
- **验收**：新增测试：mock 返回 `429` + JSON-RPC error body → 断言 `record_failure` 路径
  被走到（熔断器计数增加）；返回 `400` + error body → 断言仍是业务失败不熔断。
- **关联**：M8、D9。

```
- 状态：已完成 (792a768)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 260 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
  - 新增测试：a_gateway_failure_trips_the_breaker_even_with_a_json_rpc_error_body、
    a_bad_request_stays_a_business_failure
- 实现：`exchange()` 读完 body 后、解析前先判状态——`status == 429 || status.is_server_error()`
  → `CallError::Transport`（body 仅诊断）；其余（2xx / 其它 4xx）仍走 body 解析。
- 采用评审方推荐的折中：只把 **429 / 5xx** 判连接类，4xx 仍判业务失败。
- 文档同步：CHANGELOG.md、模块级 Failure classes 段
```

---

#### B3 · provider 增加读超时（idle timeout）

- **状态**：已完成 (bd294ff)
- **成本**：约 1 天 · **影响**：中高（长会话卡死）
- **问题**：`providers/core.rs` 只有 `connect_timeout`（10s）。服务端**接受连接后停发
  字节**（半开连接、网关静默挂起）时，`stream()` 会永久等待，一个 turn 卡死。
- **方案**：给 `reqwest::Client` 加 `.read_timeout(...)`（reqwest 0.12 支持；注意它是
  **单次读**的超时，正好适合「SSE 长时间无数据即判死」）。用一个明显大于正常 token 间隔
  的值（如 120s），并让它可配。**不要**用 `.timeout()`（那是整个请求的总超时，会误杀长
  回答）。
- **验收**：新增测试：mock server 接受连接后不发送任何字节 → 断言在 `read_timeout` 后
  收到 `StreamEvent::Error` 而非永久挂起。
- **关联**：M1。

```
- 状态：已完成 (bd294ff)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告（含 --all-targets，新集成测试已编译）
  - cargo test --workspace --locked  → 261 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
  - 新增测试：a_stalled_stream_ends_with_an_error_instead_of_hanging
    （tests/stream_timeout.rs，端到端：loopback server 发 200 头后停发 body）
- 实现：`core.rs` 抽出 `build_client(read_timeout)`，`.connect_timeout(10s)` +
  `.read_timeout(READ_TIMEOUT=120s)`，**未**设 `.timeout()`；两个 provider 各加
  `#[must_use] pub fn with_read_timeout(Duration)` 覆盖（供慢端点调大、测试调小）。
- 测试用 `std::net::TcpListener` + `std::thread` 起桩服务器，无需给 tokio 开 `net` 特性
  （护栏：未改任何依赖）。
- 文档同步：CHANGELOG.md、`ProviderCore` 客户端字段与 `READ_TIMEOUT` 文档注释
```

---

#### B4 · 重试策略：尊重 `Retry-After`、加 jitter

- **状态**：已完成 (2823117)
- **成本**：约 0.5 天 · **影响**：中
- **问题**：`providers/http.rs` 的重试忽略 `Retry-After`、无 jitter、把 409 当可重试。
- **方案**：读 `Retry-After`（秒数或 HTTP-date）作为退避下限；退避加**随机 jitter**
  （避免多实例同步捶打）；从可重试集合里移除 409。
- **验收**：新增单测覆盖 `Retry-After` 解析（秒 + date 两种）、jitter 落在区间内、
  409 不再重试。
- **关联**：M2。

```
- 状态：已完成 (2823117)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 264 通过 / 0 失败（较上轮 +3）
  - cargo doc ...                    → 0 告警
  - 新增测试：retry_after_accepts_seconds_and_a_date、jitter_stays_within_the_backoff_range、
    retry_delay_honours_a_hint_and_caps_it；retryable_status 测试补入 409（不重试）
- 实现：
  - `is_retryable_status` → `matches!(status.as_u16(), 408 | 429 | 500..=599)`（移除 409）。
  - `retry_after(headers)` → `parse_retry_after`：纯秒数 / IMF-fixdate 两种；过期日期返回 None。
  - `retry_delay(attempt, hint, seed)`：指数退避 + equal jitter（`[base/2, base]`），
    `hint` 取 `max` 作下限，`MAX_BACKOFF = 60s` 封顶；纯函数，可无睡眠单测。
  - `jitter_seed()` 用 `subsec_nanos() ^ 计数器`，同纳秒并发重试也不同。
- 采纳评审方两条预审建议：①`parse_http_date` 文档点明「只支持 IMF-fixdate」；
  ②jitter 种子混入计数器。手写日期解析而非引入 `httpdate`/`chrono`，符合护栏 #1。
- 文档同步：CHANGELOG.md
```

> **评审方核实（2026-11-19 18:49，已提交状态 `2823117`）——✅ 通过，且两条观察全部采纳**
>
> 提交版本与 18:19 的预审一致，三项都做到：
> - `retryable_status` 为 `matches!(status.as_u16(), 408 | 429 | 500..=599)`——**409 已移除**，
>   并补入 408（Request Timeout），比建议更完整。
> - `Retry-After` 两种格式都处理：纯秒数，以及 IMF-fixdate。
> - 退避加 jitter，落在 `[50%, 100%]` 区间（equal jitter），以 `MAX_BACKOFF = 60s` 封顶；
>   `hint`（`Retry-After`）作为**下限**取 `max`，语义正确。
>
> **预审的两条观察，执行方全部采纳**（难得，值得记录）：
> 1. ✅ `parse_http_date` 的文档现在明确写着「Only the IMF-fixdate form is accepted — the
>    obsolete RFC 850 and asctime forms RFC 9110 also lists are not. Real servers send
>    IMF-fixdate, and this keeps the parser dependency-free.」——正是评审方要的「把已知边界
>    写下来」。
> 2. ✅ `jitter_seed()` 改为 `nanos ^ JITTER_COUNTER.fetch_add(1, Ordering::Relaxed)`——
>    正是建议的「混入一个原子计数器」，消除了同纳秒内并发重试取到相同退避的可能。
>
> 新增 3 个测试（`retry_after_accepts_seconds_and_a_date`、`jitter_stays_within_the_backoff_range`、
> `retry_delay_honours_a_hint_and_caps_it`），已提交状态实测 **267 通过 / 0 失败**。

---

#### B5 · 流内错误与 `finish_reason` 的处理

- **状态**：已完成 (68f7a8a)
- **成本**：约 1 天 · **影响**：中
- **问题**：
  1. 流内出现 `{"error": ...}` 时被忽略（不终止、不报错）；
  2. 缺 `finish_reason` 时默认 `Stop`——被截断的流里**已解析出的 tool call 被静默丢弃**。
- **方案**：流内 `error` 对象 → 置 `failed`（与 H1 在 Anthropic 的修法一致）并终止；
  缺 `finish_reason` 且**已有 tool call** 时按「异常截断」处理（报错或标记），不要默认 `Stop`。
- **验收**：新增测试：流中插入 error 对象 → 断言事件序列以 `Error` 结束；流被截断但已含
  tool call → 断言不会静默当成功。
- **关联**：M3。

```
- 状态：已完成 (68f7a8a)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 267 通过 / 0 失败（较上轮 +3）
  - cargo doc ...                    → 0 告警
  - 新增测试：an_error_object_in_the_stream_ends_it、
    a_truncated_stream_with_a_tool_call_is_not_a_silent_success、
    a_stream_with_no_finish_reason_and_no_tool_call_still_stops
- 实现：
  - `OpenAiStreamParser` 增 `model`（用于构造 error 消息）与 `failed` 两个字段。
  - `handle_chunk` 开头：`failed` 时直接返回空；遇 `value.get("error")` → 置 `failed`，
    取 `message`（缺省 `"provider error"`），返回终结 `StreamEvent::Error`。
  - `finish` 开头：`failed` 时返回空（不再补发成功 `Done`，避免「末事件即成功」误读）。
  - `finish` 收尾前：若 `finish_reason` 缺失**且**已含 tool call → 判为异常截断，返回
    `StreamEvent::Error`，不默认 `Stop`（避免静默丢弃已解析的 tool call）。
  - 纯文本流缺 `finish_reason` 仍按 `Stop` 收尾（合法形状，见第三个测试）。
- 与 H1 在 Anthropic 的修法一致（同用 `failed` 短路）；未新增依赖、未新造抽象。
- 文档同步：CHANGELOG.md
```

> **评审方核实（2026-11-19 18:49，已提交状态 `68f7a8a`）——✅ 通过，本轮质量最高的一修**
>
> 逐条核实，三点都到位：
> - `failed: bool` 短路：`handle_chunk` 遇 `error` 置位并返回终结 `Error`；此后 `handle_chunk`
>   与 `finish` 都返回空——**不再补发成功 `Done`**。这与 H1 在 Anthropic 的修法**同构**，
>   是正确的一致性：同一类根因（「末事件即成功」）在两家 provider 上用同一模式消除。
> - 截断检测：`finish_reason.is_none() && has_tool_call` → `Error`，不默认 `Stop`。
> - **第三个测试是关键**：`a_stream_with_no_finish_reason_and_no_tool_call_still_stops`
>   验证「纯文本流缺 `finish_reason` 仍按 `Stop` 正常收尾」。这条**反向测试**防止了过度
>   修正——如果没有它，一个合法的、只是没带 `finish_reason` 的纯文本流会被误判为截断而
>   报错。**能想到补这条边界测试，说明执行方理解了修复的适用范围，而不是「见缺字段就报错」。**
>
> 评审方注：B5 是本轮（也是 B 组）质量最高的一修——根因定位准、修法与既有模式一致、
> 边界测试完整。已提交状态实测 **267 通过 / 0 失败**。

---

### C 组 · 需要项目负责人决策后再做

---

#### C1 · 信任边界：给项目配置加 opt-in

- **状态**：已完成 (d632905) · 采用方案 (c)「只读命令不启动进程」
- **执行要点见 [§1.5 · 决策一](ACTIONS.md)**——含三个命令的具体行为调整、
  `tools doctor` 的「未检查」语义（**不计为问题**，否则会与 D4 的退出码逻辑打架）、
  以及「程序未被执行」的验收方式。
- **不在本次范围**：选项 (b) `--trust-project`，留到有真实需求时再议。
- **问题**：`rsagent.toml` 可声明 `local` / `mcp-stdio` / `skill` 来源，它们在**装配期、
  任何审批之前**就被启动。`git clone && rsagent --list-tools` 会执行仓库声明的任意命令。
  README/STABILITY 已把这条写成警告，但**没有任何机制**阻止它。

```
- 状态：已完成 (d632905)，采用方案 (c)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 291 通过 / 0 失败（较上轮 289 → +2）
  - cargo doc ...                    → 0 告警
  - 新增测试：read_only_commands_never_start_a_local_source、
    read_only_mode_still_assembles_the_sources_that_start_nothing
  - 重命名：a_config_driven_local_source_is_listed_but_not_started、
    a_config_driven_mcp_stdio_source_is_listed_but_not_started
  - 按新语义改写：an_unreachable_mcp_http_source_is_not_contacted_by_a_read_only_listing、
    tools_doctor_fails_on_an_unloadable_source
  - A/B 验证：把 --list-tools 的 SourceMode 临时改回 Assemble →
    read_only_commands_never_start_a_local_source FAILED
    （`rsagent --list-tools` must not run the local source's command）
- 实现：SourceMode::{Assemble, DeclaredOnly}（二值 enum，非 bool）；DeclaredSource
  只报 kind/id，tools() 为空、health() = NotChecked；build_source 在 DeclaredOnly 下
  先校验必填字段再返回声明态；report() 对 NotChecked 隐藏工具数且不计为问题。
- 文档同步：CHANGELOG.md（Security）、README.md（信任边界 / Managing tool sources）、
  EXTENSIBILITY.md §3.6、`doctor` 帮助文本
- 说明：D4 的退出码语义保留——doctor 仍对**配置错误**（缺 `command`/`url`、未知 kind）
  退非零，只是不再探测 `local` / `mcp-*` 的可达性；相应测试已按新语义改写。
```


---

#### C2 · 记忆蒸馏的限频

- **状态**：已完成 (9ca215a) · 采用方案 (b)「每 5 轮最多一条」
- **执行要点见 [§1.5 · 决策二](ACTIONS.md)**——含计数器位置、
  「不改 `distill_messages` 与 `Memory` 存储约定（D16）、只加频率门」的边界，
  以及「连续 6 次裁剪只多 1 条笔记」的验收方式。
- **问题**：每次上下文裁剪都追加一条 `[compacted]` 笔记；该笔记下一轮进入 system prompt、
  **增大**预算占用，可能形成「裁剪 → 写笔记 → prompt 变大 → 再裁剪」的软回路。200 条上限
  能兜底，但回路本身仍在。

```
- 状态：已完成 (9ca215a)，采用方案 (b)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 292 通过 / 0 失败（较 C1 的 291 → +1）
  - cargo doc ...                    → 0 告警
  - 新增测试：compaction_notes_are_rate_limited_to_one_per_few_turns
    （窗口 40，5 条 300 字种子消息，连续 6 次 prompt 各触发一次裁剪 →
     compactions >= 6 且 `[compacted]` 笔记恰为 1 条）
  - A/B 验证：在 distill 的频率门前加 `if false &&` 临时禁用 →
    该测试 FAILED（saw 6）；恢复后通过
- 实现：agent.rs 新增常量 DISTILL_QUIET_TURNS = 5 与字段 turn / last_distill_turn；
  run_turns 每轮 turn.saturating_add(1)；distill 改 &mut self，距上次写笔记 <= 5 轮则
  直接返回；仅**实际写入**后才置 last_distill_turn（空 digest 不启动静默窗）。
  未改 distill_messages 的内容/格式，未动 Memory 存储约定。
- 文档同步：README（Memory 节 + --memory 说明）、ARCHITECTURE.md §6、EXTENSIBILITY.md §3.7、
  CHANGELOG.md（Fixed）
```

---

#### C3 · `docs/REVIEW.md` 的维护归属

- **状态**：**已决策**
- **结论**：`REVIEW.md` 已纳入版本控制（`9127e31`）。**由评审方维护**，执行方不要改写其
  结论段；执行方可在文末追加「复核记录」。

---

## 3. 不要做的事（防失控护栏）

评审方会按这五条检查每一轮改动。**违反任何一条，即使测试全绿也会被退回**：

1. **不要引入新依赖**去解决 A 组问题。A1–A5 全部可用现有代码 + 标准库完成。新增依赖需要
   在 PR 描述里给出「为什么现有依赖做不到」的具体理由（北极星①）。
2. **不要新造抽象**。A1 是给已有 trait 方法补实现，A2 是改一个已有函数——都**不是**新缝。
   如果发现自己在写第 3 个 trait / 第 2 个注册中心，停下来重新想（北极星④）。
3. **不要用 `#[allow]` 压 lint**。用 `#[expect(..., reason = "…")]` 并写明理由。
4. **不要在业务代码里加 `#[cfg]`**。平台差异一律进 `platform.rs`（AGENTS.md）。
5. **不要顺手重构无关代码**。一条任务 = 一个提交 = 一个主题。评审时 `git show` 应该能一眼
   看完。

另外：**文档必须同步**（北极星⑤）。每修一条，`CHANGELOG.md` 记一条 Fixed/Changed；
若用户可见行为变化，`README.md` 同步；若涉及扩展契约，`docs/EXTENSIBILITY.md` 同步。

---

## 4. 每轮的验收模板

执行方做完一条后，把下面这段填好贴在条目末尾：

```
- 状态：已完成 (<commit>)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → N 通过 / 0 失败（较上轮 +M）
  - cargo doc ...                    → 0 告警
  - 新增测试：<测试名 1>、<测试名 2>
- 文档同步：CHANGELOG.md / README.md / EXTENSIBILITY.md（勾选实际改动的）
```

---

## 5. 评审节奏

- **触发**：评审方按计划任务定期检查 `git rev-parse HEAD`。若与上次评审基线不同，做一次
  全量复评并更新本文件；若相同，只做轻量健康检查（门禁 + 是否有新提交）。
- **基线记录**：本文件每次复评后在 §6 追加一行。
- **⚠️ 基线必须涵盖 CI 与构建配置**（2026-11-20 10:49 修正）：
  **不要只用 `git log -1 -- crates/`**。D4 只改了 `.github/workflows/ci.yml` 与新增
  `deny.toml`，该命令返回的仍是上一个 `crates/` 提交，**会让人以为「无代码改动」而整轮
  跳过 D4**。正确的基线检查：

  ```bash
  git log -1 --format=%h -- crates/ .github/ deny.toml
  ```

  **理由**：CI workflow 是「项目怎么被验证」的定义，`deny.toml` 是依赖安全策略——它们与
  `crates/` 同等重要，只是恰好不在 `crates/` 下。评审方本轮差点因此漏审 D4。
- **⚠️ 基线还必须涵盖「契约文档」——改用双基线**（2026-11-26 修正，**第二次修正基线口径**）：
  上面那条修正后，基线仍是 `crates/ .github/ deny.toml`，**看不见只改文档的修复**。
  **G1 正是实例**：它是关于 `AGENTS.md` 的发现，修复提交 `bb94eb4` 也只改 `AGENTS.md`——
  **代码基线一动不动**。若按本条下面「基线相同就不改文档」的字面规则，这一轮会
  **直接跳过对 G1 的核实**，而 G1 当时**正是唯一未完成项**。

  | 基线 | 命令 | 变了做什么 |
  | --- | --- | --- |
  | **代码基线** | `git log -1 --format=%h -- crates/ .github/ deny.toml` | 全量复评（**含四道门禁**） |
  | **契约文档基线** | `git log -1 --format=%h -- AGENTS.md README.md STABILITY.md CHANGELOG.md docs/EXTENSIBILITY.md docs/ARCHITECTURE.md` | **仅文档复评**：逐条回读被改的承诺；**不重跑四道门禁**，但**必须跑 `cargo test -p rsagent --test docs`**（理由见下） |

  **理由（这条比上一条更要紧）**：本项目价值最高的一类缺陷是「**文档承诺与实际不符**」
  （A1 / A5 / D7 / D8 / D9 / E5 / E6 / E7 / G1 / G2），而**这类缺陷的修复恰恰最可能只改文档**。
  用一个**看不见文档**的基线去检测它，是自相矛盾的——**检测器对它所检测的对象是盲的**。

  > **⚠️ 但「文档改动不用跑测试」是错的——本次修正当场就验证了这一点。**
  > `crates/rsagent/tests/docs.rs:80` 的 `every_relative_markdown_link_resolves()`
  > **会遍历仓库根下每一个 markdown 文件**（`markdown_files(root)`），
  > 另一条 `the_public_api_table_matches_the_crate_roots()` 读 `STABILITY.md`。
  > 也就是说：**改文档同样能让测试变红。**
  > 因此文档复评的**最低测试集**是 `cargo test --locked -p rsagent --test docs`（约 10 秒），
  > 而不是「一条都不跑」。其余三道门禁（fmt / clippy / doc）不读 markdown，可安全跳过。

- **⚠️ 第三次修正基线口径（2026-11-27）：触发条件改为「以上次评审提交为起点」，两条基线只用于定范围。**

  **I1 的修复只改 `docs/tool-call-journey.html`**——它**既不在代码基线里，也不在契约文档基线里**
  （契约基线只列了 6 个 `.md` 文件，**没有列 `docs/*.html`**）。**两个基线同时纹丝不动。**
  本轮之所以没漏，纯粹因为评审方额外看了一眼 `git log <上次评审提交>..HEAD`。

  **正确做法：把「有没有东西要复核」与「要复核到什么程度」分开。**

  | | 用什么判断 | 说明 |
  | --- | --- | --- |
  | **触发（判有无）** | `git log --oneline <上次评审提交>..HEAD` | **以上次评审提交为起点**，不用任何按路径过滤的基线 |
  | **范围（判深浅）** | 看上面列出的提交碰了哪些路径 | `crates/ .github/ deny.toml` 动过 → 全量四道门禁；只动文档 → 只跑 `cargo test -p rsagent --test docs`；两者都动 → 全量 |

  **契约文档基线仍有用**——它回答「哪几个文件里的承诺需要逐条重读」——**但它不是触发器**；
  且应把 `docs/*.html` 一并列入（两页都载有可证伪的语义断言，I1 正是其中之一）。

  > **通用教训（已第三次兑现）：检测器不能按「我以为重要的路径」来过滤。**
  > 第一次是 `crates/` 漏掉 `.github/`，第二次是代码路径漏掉 `AGENTS.md`，
  > 第三次是文档路径漏掉 `docs/*.html`。**每次都是同一个根因：过滤器比现实窄。**
  > 而「过滤器该包含哪些路径」无法预先穷举——所以**触发器应当以「相对上次评审的差集」为准**，
  > 路径过滤只用来**决定复核深度**。这是本项目第三次、也是最后一次修正这条规则。

- **不重复空跑**：若本次 `HEAD` 与**上一次检查时的 HEAD 完全相同**（不只是代码基线相同），
  则上一次的测试结果对同一提交仍然成立，**不必重跑**——只需确认工作区干净并汇报即可。
  同一提交上反复跑同一套测试不产生任何新信息。（2026-11-19 20:19–21:19 连续三轮
  `HEAD` 均为 `2298a8c`，第 3 次起即适用本条。）
- **停滞提醒**：若连续 **≥3 轮**无代码改动，评审方应在汇报中提示「无代码改动」，并列出
  **当前真正未完成的事**——**不要照抄旧清单**。

  > **2026-11-25 更新**：此前的写法是「列出待决策项（§2 的 C 组）与下一阶段建议（§7）」，
  > 但**这两处都已清空**（C1/C2 已于 2026-11-23 拍板；§7 的 D1–D9 已全部完成）。
  > 照旧措辞会让未来的轮次去找不存在的待办。**当前实际未完成的只有**：
  > §1.5 的 **C1 + C2**（已决策、待执行），以及 `--cwd`/`--verbose` 的 E2E 覆盖。
  > **若连这些也完成了，就该如实说「队列为空」，而不是硬凑条目。**

  > ⚠️ **但不要把「无代码改动」直接说成「项目停滞」——那可能是误读。**
  >
  > 2026-11-19 20:00 项目负责人调整了工作流：**定时任务只负责「检测变动」，不再执行优化**；
  > 真正的优化由执行方**在对话中按需完成**。因此「一段时间没有新提交」是**设计如此**，
  > 不等于执行方卡住。
  >
  > 评审方判断「我的意见是否已被接收」的正确依据不是 git，而是执行方的标记文件
  > **`.workbuddy/review-watch.txt`**（两行 SHA-1，分别为执行方**已处理**的
  > `docs/REVIEW.md` 与 `docs/ACTIONS.md` 哈希）。执行方每完成一轮优化才更新它；
  > 检测任务读它来判断是否有待处理变动。核对方法：
  >
  > ```bash
  > # 与 .workbuddy/review-watch.txt 的两行比对
  > git hash-object docs/REVIEW.md
  > git hash-object docs/ACTIONS.md
  > ```
  >
  > **不一致 = 评审意见尚待执行方处理**（检测任务会持续提醒，不会漏）；**一致 = 已处理**。
  > 2026-11-19 20:19–次日 00:49 连续多轮无代码改动，但当时标记与文件**不一致**，
  > 说明意见在队列中而非被忽略。**先查标记，再下结论。**
  >
  > **⚠️ 2026-12-02 更正：上面的核对方法无效——标记里的两行不是 `git hash-object` 的值。**
  > 评审方实测：当前标记为 `804193fb820a349ce9316e211b887b2b052e8719` /
  > `3a92ca4dd7bb924d4fcbdc2e4f0b77b97b4b866c`，而
  > ①它们**不等于**任何一版 `docs/REVIEW.md` / `docs/ACTIONS.md` 的 `git hash-object`；
  > ②`git cat-file --batch-all-objects` 显示**这两个对象根本不在对象库里**；
  > ③遍历全部 108 个历史 blob（`git rev-list --all -- docs/REVIEW.md docs/ACTIONS.md`
  > 逐提交取 `rev-parse <c>:<path>`）**也没有一个匹配**；
  > ④当前两文件的**原始字节 SHA-1**（`9bb1413c…` / `ba0568cb…`）同样不匹配。
  > **结论：不能拿 `git hash-object` 与它比对**——两者不可比，永远「不一致」，
  > 于是「评审意见尚待处理」这个判断**永远为真、也就永远没有信息量**。
  > 标记确实在变（`c3b3da04…`/`eba3d2fd…` → `804193fb…`/`3a92ca4d…`），所以它是活的，
  > 只是**语义未知**（可能是执行方工作副本的中间态、或另一种规范化后的摘要）。
  > **在这条查清之前，评审方只用它做「有没有变过」的粗判，不再据此断言「已处理 / 未处理」**；
  > 真正的依据回到 `git log <上次评审提交>..HEAD`（§5 的触发器）。
  > **若执行方希望保留这份回执，请让它写 `git hash-object` 的输出**——否则建议删掉它，
  > 一个永远不等的比对只会误导下一个读它的人。

---

## 6. 复评历史

| 日期 | 代码基线 commit | 测试数 | 评分 | 主要变化 |
| --- | --- | --- | --- | --- |
| 2026-11-19 | `73fb63b` | 243 | **9.1** | H1–H7 + M16/M17 已修复并核实；建立本清单，提出 A1–A5 / B1–B5 / C1–C3 |
| 2026-11-19 | `e1906b5` | 251 | **9.3** | A1+A2+A3 已完成并核实（`cf67bf8`/`9029cc3`/`e1906b5`）；护栏全过；M5/M10/M14 关闭 |
| 2026-11-19 | `75eb483` | 254 | **9.4** | A4+A5 已完成并核实（`ab178bc`/`75eb483`）；**A 组 5/5 完成**；护栏全过；M12/M13 关闭 |
| 2026-11-19 | `bd294ff` | 261 | **9.6** | B1+B2+B3 已完成并核实（`c427a3b`/`792a768`/`bd294ff`）；**B 组 3/5**；护栏全过；M9/M8/M1 关闭 |
| 2026-11-19 | `68f7a8a` | 267 | **9.8** | B4+B5 已完成并核实（`2823117`/`68f7a8a`）；**🎉 A 组 5/5 + B 组 5/5 全部完成**；工作区干净；M2/M3 关闭 |
| 2026-11-20 | `d7919c2` | 276 | **9.9** | **D1+D2 已完成并核实**（`9506b4a`/`d7919c2`）：审批与退出码首次有 E2E 回归保护；新增 `--faux-tool`；**契约性行为零覆盖的结构性缺口已关闭** |
| 2026-11-20 | `466515d` | 278 | **9.95** | **D7+D8+D9 已完成并核实**（`a326913`/`9b53edb`/`466515d`）：文档契约三处不一致清空；**契约表与 crate root 由双向测试锁定，不再能漂移**；全仓库 markdown 链接检查上线 |
| 2026-11-20 | `3270e5b` | 279 | **9.96** | **D3 已完成并核实**（`3270e5b`）：三个「因错误原因通过」的测试变成真会红的测试；测试与仓库根/开发机环境隔离（附 A/B 证明） |
| 2026-11-20 | `a27c91c` | 279 | **9.97** | **D4 已完成并核实**（`a27c91c`，只改 CI + 新增 `deny.toml`）：六项 CI 加固全部落地；**远端 7/7 job 全绿**；评审方修正了会漏审 CI-only 改动的基线规则 |
| 2026-11-24 | `0f6c562` | 289 | **9.99** | **E1–E7 + D5 已完成并核实**（8 项）：测试 279 → 289；**`audit` job 抓到并修掉 RUSTSEC-2026-0592**（`url` 栈溢出可 abort 进程）；E7 执行方有理有据地否定了评审方的推荐 |
| 2026-11-26 | `fe411cf` | 297 | **9.98** | **C1+C2+F1+F2 已完成并核实**（4 项）：测试 289 → 297；**队列清空**；六维质量审核新增 §11；**新增规范自查发现 G1**（AGENTS.md 规则 2 的「only」与代码不符） |
| 2026-11-26 | `fe411cf`（代码基线**未变**，仅 `AGENTS.md` 变） | 297（未重跑） | **9.98** | **G1 已修复并核实**（`bb94eb4`，采用方案 (a)，措辞与代码逐处对上）；**新增 G2**（规则 2 的普适断言仍有一处例外：`HealthProbe`）；**评审流程修正为双基线**（见 §5）——本轮正因旧基线看不见 `AGENTS.md` 才差点漏掉 G1 |
| 2026-11-27 | `91b8580`（契约文档基线 `4912b27`） | **299** | **9.99** | **G2 + H1 已完成并核实**（`4912b27`/`91b8580`）：G2 删掉全称断言、只留例子（**未改代码**，建议被完整采纳）；H1 补上 `--cwd`/`--verbose` 的 E2E（+2 测试，各带对照）；**🎉 任务队列清空，无已知待办**；**双基线规则首次真正拦下东西**——G2 只改 `AGENTS.md`，旧口径会漏掉 |
| 2026-11-27 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **空闲核查发现 I1**（见 §8.8）：`docs/tool-call-journey.html` 第 6 步把 `Error` 与 `Aborted` 的性质**说反**、第 3 步三件事顺序写错；同页其余 **9 步与全部数字/规则实测准确**（`3/4` 预算、`32_000` 截断、审批顺序、`is_sequential` 整批语义、7 个源码路径）。**「HTML 两页无门禁保护」由此从理论风险变成已发生事实。** |
| 2026-11-27 | `91b8580`（**两条基线均未变**——I1 只改 `docs/tool-call-journey.html`，**不在任何基线里**） | 299（未重跑四道门禁；只跑 `cargo test -p rsagent --test docs` ✅ 2/2） | **9.99** | **I1 已完成并核实**（`e0406bf`）：第 6 步的错误语义与第 3 步的顺序**逐句改对**；**执行方另发现 I1 未提的第三处**（「发出」chips 的顺序）——**评审方「顺序不影响可观察事件」的判断被证伪并已在 §8.8 更正**。**🎉 队列清空，无已知待办。** 本轮同时暴露**第三次基线口径缺陷**（`docs/*.html` 不在任何基线里）并已修正（见 §5） |
| 2026-11-27 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **空闲核查换了个新角度：CLI 界面覆盖普查 → 新增 J1**（见 §8.9）。把 `--help` 的 26 个真实选项与测试的实际引用逐一对照后，发现 **`--anthropic` / `--no-bash` / `--allow-outside-cwd` 三个已文档化的 flag 零行为覆盖**——它们的引用计数为 1，唯一引用就是 `help_lists_the_flags()` 里那个断言「flag 出现在 `--help` 中」的数组。**`--anthropic` 最值得补**：`README.md:121` 承诺会打印 `OPENAI_API_KEY` **或** `ANTHROPIC_API_KEY`，而测试只锁了前者（`cli.rs:342-387`）。**这不是缺陷（三个 flag 实现都正确），是回归保护缺口。** 另发现评审工具自身的坑：**`Get-Content` 在本环境会错误解码 UTF-8**（2,715 行的 `docs/ACTIONS.md` 报 1,493 行），行号一律改用 `read`/`grep`/.NET API |
| 2026-11-28 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **继续 CLI 覆盖普查 → 新增 J2 / J3 / J4**（见 §8.9）。**J2**：`openai.rs:282-286` 写入 `temperature`/`max_tokens` 的四行**没有任何断言**，而 Anthropic 的兄弟测试（`anthropic.rs:781-812`）测了——**删掉这四行，299 个测试全绿**；纯函数单测即可补，已附工单。**J3**：`--thinking` + `--temperature` 在 OpenAI 侧**无护栏**（`main.rs:687-693` 无交叉校验、`openai.rs:282-290` 两个字段各自独立写入），而 Anthropic **有**护栏（`anthropic.rs:315-324`）且 README 只写了 Anthropic 那一半（`README.md:705-709`）——OpenAI reasoning 模型（o 系列 / GPT-5+）**拒绝非默认 temperature**（外部资料，评审方无法实测）。**建议只改文档**：按 model id 建表会腐烂、无条件丢弃会静默忽略用户的 flag。**J4**：`Model.reasoning` 是**只写不读**的公开字段（全树 9 处全是赋值），**不是缺陷**，建议改文档注释 |
| 2026-11-28 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **审计决策记录 D1–D16 → 新增 J5 / J6**（见 §8.9）。**J5**：`tools add`/`remove` 的「保留注释」承诺（`crates/rsagent/src/tools.rs:4-5` + 决策记录 **D11**）**零回归保护**——评审方**实测行为是对的**（带 3 条注释 + 空行 + 刻意排序的 `rsagent.toml`，跑一次 `tools add` 后**全部原样保留**），但 `cli.rs` 四个相关测试（`:1471`/`:1507`/`:1548`/`:1586`）**全部从空配置或无注释的最小配置起步**，`crates/rsagent/src/tools.rs` 自身零测试——**把 `toml_edit` 换成 `toml` 会让 299 个测试全绿而承诺静默失效**。**这是 `toml_edit` 这个依赖的唯一理由**，而北极星①是「更少依赖」，故它正是未来最小化时第一个被清掉的东西；工单约 10 分钟、无新依赖。**J6**：决策记录 **D9** 只记了「`web` 把任意 HTTP 响应判为业务失败」，没记 **MCP 来源把 429/5xx 判为连接类**这条**有意的不对称**（`mcp_http.rs:239-247` vs `web.rs:305-312`）及其原则（**来源只有一个端点时，失败才有来源健康的信息量**）；两侧都有测试锁住，**建议只改文档**。同轮另核实 **D1**（全仓库 `Cargo.toml` 无 `crate-type`/`cdylib`）、**D10**（`crates/rsagent-agent/src/event.rs:15-22` 的 `#[serde(tag = "type", rename_all = "camelCase", rename_all_fields = "camelCase")]`）、**D12**（`crates/rsagent-agent/src/breaker.rs:45/47/251/260-261` 的墙钟秒还原 + 4 条测试）**均成立** |
| 2026-11-28 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **K1 的另一半 → 新增 K1b**（见 §8.10）。K1 防住**新的**静默缺口，K1b 把**已有的**显式声明出来：给「不被构建验证的部分」一份清单（两个 HTML 图解页、J1 的三个 flag、J2 的采样参数、J5 的注释保留、J6 的 D9 不对称），约 10 行、**不写测试**——**看不见的缺口会被当作已覆盖，声明过的缺口才能被预算**。**评审方明确考虑并否决了「给两页加符号存在测试」**：①抓不到 I1 那类**散文语义**错误（符号一个都没错）；②两页共 **149 个 `<code>` 片段**，按「像标识符」筛出 **45 个候选**，其中 `biased`/`content`/`continue`/`details`/`terminate`/`Start`/`Done`/`Error` 等是字段名或代码片段，**需要人工 allowlist**；③**人工 allowlist 就是快照、会腐烂**（E5/G1/G2 那条教训），且会让两页**看起来受保护**，制造**假信心**——比没有测试更糟。**实测正面结果**：45 个候选**今天全部真实存在**（含 `word_count`，出自 `crates/rsagent-agent/examples/custom_tool.rs` 与 `tool.rs:205` 的文档示例）——**两页的符号层是准的，缺的只是「谁保证它一直准」** |
| 2026-11-28 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **评审方收敛产出方式 → 新增 K1**（见 §8.10）。连续三轮的空闲普查产出了 J1 / J2 / J5 / J6，本轮认定**它们不是四个问题，是同一个问题**——*一条被写下来的承诺，没有任何东西会在它被违反时报警*。**证据在同一文件相隔四行**：`Cargo.toml:52-53` 的 `toml = { default-features = false, features = ["parse"] }`（注释「只需要 parser；`display` 会带来一个我们从不使用的 writer」——评审方**核实属实**：全树 `toml::` 只有 `from_str` 两次、零 `to_string`；**且 feature flag 让它成为编译期性质，误用即编译错误、不可腐烂**）vs `:54-55` 的 `toml_edit`（保留注释——**行为对但无任何强制**，即 J5）。**建议在 `docs/EXTENSIBILITY.md` §8 的 PR 清单加一条**：每条新增的文档承诺或新依赖理由，能指出**由什么强制**——编译器 / 测试 / **没有**；选「没有」就必须补一个测试。该判据也解释了 §2.4 不变量 1/2/3/7/8 为何从不出问题（全属编译器强制类）。同轮另核实 **`reqwest` 的 `rustls-tls` 生效**（锁文件里**无 `native-tls`/`openssl`**，只有 `rustls`/`ring`）与**依赖规模 178 个包**（文档未写死此数） |
| 2026-11-30 | `91b8580`（空闲轮，**基线未变**） | 299（未重跑） | **9.99** | **空闲核查换第三条线：打包承诺 → 新增 K2**（见 §8.10）。`CHANGELOG.md:34-37` 承诺「三个 crate 可以打包并发布到 crates.io」——**元数据那半属实**（三 crate 的 `description`/`keywords`/`categories`/`readme` 齐全；`Cargo.toml:23-24` 路径依赖带 `version = "0.1.0"`），**但 CI 五个 job（`check`/`docs`/`msrv`/`examples`/`audit`）里没有一个跑 `cargo package`**；且 `cargo package --list -p rsagent` 的清单**不含 `STABILITY.md` / `CHANGELOG.md` / `LICENSE` / `docs/`**，而 `crates/rsagent/tests/docs.rs:14-16` 的 `repo_root()` 指向 `CARGO_MANIFEST_DIR/../..` → **发布出来的 crate 跑 `cargo test` 时 `the_public_api_table_matches_the_crate_roots` 会 panic、`every_relative_markdown_link_resolves` 会因包内 README 的六个相对链接全部悬空而失败**（且它会扫 registry 里其他 crate 的 markdown，结果取决于本机缓存）。**`cargo publish` 不会发现**（package 的校验是构建不是测试）。建议 `crates/rsagent/Cargo.toml` 加 `exclude = ["tests/docs.rs"]`（它是工作区完整性测试，不是 crate 测试）。**验证边界**：本机 `cargo package` 因无 registry 凭据无法完成，依据是 `--list` 清单 + 逐行读源码，**未端到端复现** |
| 2026-11-30 | `4f60c97`（契约文档基线 `e73670c`） | **304** | **9.99** | **🎉 J/K 轮全部完成并核实**（`1be7fdd` / `e73670c` / `4f60c97`）：测试 299 → **304**；**评审方逐条回读**——J1a/J2/J5 三个测试**与工单逐条对应**（J2 含我要求的**反向断言**「未设置时两个键都不存在」，J5 用「旧注释还在」而非「新条目在」作判据，J1a 含负面断言 `!stderr.contains("OPENAI_API_KEY")`）；J3 的 README 补句、J4 的 informational 注释、J6 折进 D9（**不加 D17**，以免 `D1–D16` 范围陈述过期）、K1 的 PR 清单项、K1b 的 §8.1、K2 的 `exclude` + CI `package` job **全部按建议落地**。**K2 的修复经我独立验证**：`cargo package --list -p rsagent` 从 16 项降为 15 项、`tests/docs.rs` 已消失，且**包内剩下的 `tests/cli.rs` 是自足的**（`env!` 只有 `CARGO_BIN_EXE_rsagent`/`CARGO_PKG_VERSION`，`../` 只出现在注释里）。**执行方一处比我的工单更强**：证明 `cargo package`（含 `--no-verify`）对两个下游 crate **必然失败**（路径依赖带 `version` 会被改写成 registry 依赖，而 `rsagent-ai` 未发布），故 CI 只能用 `--list`。**🆕 新增 K3**：`docs/EXTENSIBILITY.md` §8.1 的「不被构建验证」表**在同一次提交里就过期了**（写入 `14:42:24`，关闭其中三行的测试 `14:42:17`——**测试在先、相隔 7 秒**）。**护栏复核**：零 `#[allow]`/`#[expect]`、零新依赖、无 `unsafe`/`TODO`、无无关重构 |

> **基线口径（双基线）**：这里记的是**最后一个改动 `crates/`、`.github/` 或 `deny.toml` 的提交**。
> 查代码基线：`git log -1 --format=%h -- crates/ .github/ deny.toml`。
> **不要只用 `crates/`**——D4 只改了 CI，旧口径会误判为「无代码改动」。
> 评审文档自身的提交（`docs/REVIEW.md`、`docs/ACTIONS.md`）不计入。
>
> **契约文档基线**：`git log -1 --format=%h -- AGENTS.md README.md STABILITY.md CHANGELOG.md docs/EXTENSIBILITY.md docs/ARCHITECTURE.md`。
> **为什么要两条**：本仓库价值最高的一类缺陷是「文档承诺与实际不符」（A1/A5/D7/D8/D9/E5/E6/E7），
> **而这类缺陷的修复往往只改文档**——G1 与 G2 都只改了 `AGENTS.md`。
> 只用代码基线，**G1 和 G2 都会被报成「无改动」而永远漏掉**（见 §3.13 与 §5）。

### 本轮（空闲轮 · 两条基线均未变）复评记录（2026-12-02）

**状态**：`git rev-list --count 8040a49..HEAD` = **0**，代码基线 `4f60c97`、契约文档基线
`e73670c` 均未变，`docs/` 工作区干净。按 §5 规则**未重跑四道门禁、未改契约文档**。

**本轮唯一的产出是一次对自己工具链的更正**：评审方一直用
`.workbuddy/review-watch.txt` 的两行 SHA-1 判断「我的意见是否已被执行方处理」，
**而这个核对方法不成立**——那两行不是 `git hash-object` 的值。实测四条证据（对象不在
对象库里、108 个历史 blob 全不匹配、原始字节 SHA-1 也不匹配）与结论见 §5 的更正块。
**影响**：过去多轮里「标记与我的哈希不一致 → 意见仍在队列中」这句话，
**是拿两个不可比的值在比，因此永远成立、也就没有信息量**。
**修正后的做法**：触发与判据一律回到 `git log <上次评审提交>..HEAD`（§5 触发器），
标记只用作「有没有变过」的粗判。

**评分不变（9.99）**：这是评审方自身流程的更正，不涉及项目代码或文档。

### 上一轮（**两条基线同时移动**）复评记录（2026-11-30 · J/K 轮）

**状态**：`git log 473a47c..HEAD` 有 **5 个新提交**，**两条基线同时移动**——
代码基线 `91b8580` → **`4f60c97`**，契约文档基线 `4912b27` → **`e73670c`**。
按 §5 规则做**全量复评**（四道门禁 + 逐条核实 + 护栏复核）。

**这是评审方连续十一版未被读取之后，执行方第一次消费队列——而且是一次性把 J/K 两组的
九条全部做完。** 提交序列：`1be7fdd`（J1a + J2 + J5 的五个测试）→ `e73670c`（K1 + K1b + J3 +
J4 + J6 的文档改动）→ `4f60c97`（K2 的打包修复 + CI job）→ `8d43827`（记录到 `docs/ACTIONS.md`）
→ `c3a96e2`（memory 日志）。

**评审方逐条核实（全部通过）**：

| 条目 | 结论 |
| --- | --- |
| J1a `the_anthropic_flag_names_its_own_env_var` | ✅ **与工单逐条对应**——`temp_dir("no-key-anthropic")`、`env_remove` 两个变量、`--anthropic --print hi`、exit 2、三条断言（含**负面断言** `!stderr.contains("OPENAI_API_KEY")`） |
| J2 两条 `build_request_body` 单测 | ✅ 正面 + **反向断言**都在；执行方还发现并说明了一处**工单本身的错**：`StreamOptions.temperature` 是 `f32`，`json!(0.2)` 与加宽后的值不相等，故用 `json!(0.2f32)` |
| J5 两条 `tools add`/`remove` 测试 | ✅ 用「**旧注释还在**」作判据（而不是「新条目在」）——这正是能把 `toml_edit` 与 `toml` 区分开的那条断言；add 与 remove **对称覆盖** |
| J3 / J4 / J6 | ✅ 全部**只改文档、未动代码**；J6 折进 **D9** 而不是新增 D17——**避免了让 `D1–D16` 这类范围陈述立刻过期**，这个取舍是对的 |
| K1 PR 清单项 / K1b §8.1 | ✅ 按建议落地；§8.1 还**把我否决「符号存在测试」的三条理由原样记下**，免得后人重新发明它 |
| K2 `exclude` + CI `package` job | ✅ **经我独立验证生效**（清单 16 → 15 项）；且包内剩下的 `tests/cli.rs` **自足** |

**四道门禁（评审方独立复跑 @ `4f60c97`）**：fmt ✅ 干净 · clippy ✅ 0 警告 ·
**test ✅ 304 / 304**（28+69+2+125+36+7+2+7+20+3+1+2+2）· doc ✅ 0 告警——
**与执行方自报的数字一致**。

**护栏复核**：零 `#[allow]`/`#[expect]`、**零新依赖**（`Cargo.toml` 的唯一改动是 `exclude` 键）、
无 `unsafe`/`TODO`、无无关重构。✅

**🆕 K3（本轮唯一的新发现）**：`docs/EXTENSIBILITY.md` §8.1 的「不被构建验证的部分」表
**在同一次提交里就过期了**——表由 `e73670c`（14:42:24）写入，而关闭其中三行的测试由
`1be7fdd`（14:42:17）写入，**测试在先、相隔 7 秒**。详见 §8.10 K3：**根因是那张表把
「结构性无法验证」（稳定）与「尚未验证」（工单，货架期以天计）混在了一起。**

**评分不变（9.99）**：J/K 两组都是回归保护缺口与文档一致性项，**没有一条是修 bug**；
K3 与「两页 HTML 无门禁保护」是同一个根因，**不重复扣分**。

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-30 · 第五轮）

**状态**：`git log 6e40649..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`6e40649`，代码基线 `91b8580`，契约文档基线 `4912b27`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。
（**watch 标记仍停在 `c3b3da04…`/`eba3d2fd…`**，而评审方最新哈希是 `1cc536a7…`/`9c8caf09…`
——执行方已**连续十版以上未读**。）

**本轮不再重复同一串状态命令**（运行时已就「重复完全相同的工具调用」告警一次），改为**沿一条
新线核查**：`CHANGELOG.md` 里那条**最具体、最容易验证**的承诺——「三个 crate 可以打包并发布到
crates.io」。**结果见 §8.10 K2**：元数据那一半属实（三个 crate 的
`description`/`keywords`/`categories`/`readme` 齐全、路径依赖带 `version`），**但没有任何 CI job
跑过 `cargo package`**，而且**发布出来的 `rsagent` crate 跑 `cargo test` 会失败**——
`tests/docs.rs` 的 `repo_root()` 指向包外，而 `STABILITY.md` / `CHANGELOG.md` / `LICENSE` /
`docs/` **都不在包里**。

**评分不变（9.99）**：K2 只影响在 published / vendored 源码上跑测试的打包方，**不影响把 crate
当依赖的用户**，也不影响 `cargo publish` 本身（它的校验是构建，不是测试）。

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-28 · 第四轮）

**状态**：`git log c02d845..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`c02d845`，代码基线 `91b8580`，契约文档基线 `4912b27`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。
（**watch 标记仍停在 `c3b3da04…`/`eba3d2fd…`**，而评审方最新哈希是 `5e389386…`/`68558318…`
——执行方已**连续五版未读**。）

**本轮做的是 K1 的另一半**：K1 防住**新的**静默缺口，**K1b 把已有的显式声明出来**——给
「不被构建验证的部分」一份约 10 行的清单（两个 HTML 图解页、J1 的三个 flag、J2 的采样参数、
J5 的注释保留、J6 的 D9 不对称）。**看不见的缺口会被当作已覆盖，声明过的缺口才能被预算。**

**本轮同时否决了一个看起来显然的修法**：给两个 HTML 页加「符号存在」测试。理由见 §8.10 K1b
（抓不到 I1 那类散文语义错误、需人工 allowlist、allowlist 会腐烂并制造假信心）。
**实测数据**：两页共 **149 个 `<code>` 片段**（82 + 67），筛出 **45 个候选标识符**，
**今天全部真实存在**（含 `word_count`）。

**评分不变（9.99）**：K1b 与 K1 一样，是评审方对自己产出方式的收敛，**不是项目缺陷**。

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-28 · 第三轮）

**状态**：`git log 6c0f4f1..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`6c0f4f1`，代码基线 `91b8580`，契约文档基线 `4912b27`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。
（**watch 标记仍停在 `c3b3da04…`/`eba3d2fd…`**，而评审方最新哈希是 `fb9586cb…`/`1b2c2d9e…`
——执行方已**连续四版未读**：`0bb9459`、`8ad7456`、`0621967`、`6c0f4f1`。）

**本轮做的不是又一次普查，而是评审方对自己产出方式的收敛**。连续三轮空闲普查产出了
J1 / J2 / J5 / J6 四条，本轮认定**它们不是四个问题，是同一个问题**：*一条被写下来的承诺，
没有任何东西会在它被违反时报警。* 由此提出 **K1**（见 §8.10）——建议在项目自己的 PR 清单里
加**一条**判据（「这条承诺由什么强制：编译器 / 测试 / 没有」），而不是逐个去补六个测试。

**K1 的证据是评审方本轮实测出来的，且在同一个文件里相隔四行**：`Cargo.toml:52-53` 的
`toml`（只有 parser）与 `:54-55` 的 `toml_edit`（保留格式编辑）——前者的理由**由 feature flag
在编译期强制**（误用 `toml::to_string` 是编译错误，**不可腐烂**），后者的理由**无任何强制**
（换成 `toml` 后 299 个测试全绿，即 **J5**）。

**同轮附带核实**（记入 §9）：`reqwest` 的 `rustls-tls` 生效（锁文件**无 `native-tls`/`openssl`**）；
依赖规模 **178 个包**（文档未写死此数）；`toml::` 全树只有 `from_str` 两次、零 `to_string`。

**评分不变（9.99）**：K1 是评审方对自己产出方式的收敛，**不是项目缺陷**，也不构成扣分项。

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-28 · 第二轮）

**状态**：`git log 0621967..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`0621967`，代码基线 `91b8580`，契约文档基线 `4912b27`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。
（**watch 标记仍停在 `c3b3da04…`/`eba3d2fd…`**，而评审方最新哈希是 `096adb09…`/`d1ebeb5e…`
——执行方已**连续三版未读**：`0bb9459`、`8ad7456`、`0621967`，故 J1–J4 都还在其待处理队列里。）

**本轮换了第三个角度**：前两轮普查 CLI 的**覆盖**，这一轮普查 **`docs/EXTENSIBILITY.md` §7
决策记录 D1–D16 的「承诺 vs 实际」**。选这个角度的理由：E6 已经证明，**决策记录里一条过时的
前提可以主动诱发回归**（D15 说「默认类别取最严的 `exec`」，而后人若信了它就会删掉 A1 补上的
显式 `permission()`）。

**审计结果**：**D1、D10、D12 逐条成立**（证据见下表与 §9）；**D11 与 D9 各有一个缺口**，
即 **J5** 与 **J6**（见 §8.9）。

- **J5（建议做，约 10 分钟）**：`tools add` / `remove` 的「保留注释」承诺**零回归保护**。
  评审方**实测行为是对的**——在临时目录写一份带 3 条注释、1 个空行、刻意排序的 `rsagent.toml`，
  跑 `rsagent --cwd <dir> tools add weather --kind web --url https://example.com/api` 后，
  **注释、空行、字段顺序全部原样保留**，新条目干净追加，退出码 0。**但四个相关测试全部从
  空目录或无注释的最小配置起步**（`cli.rs:1471`/`:1507`/`:1548`/`:1586`），
  `crates/rsagent/src/tools.rs` 自身零测试。**把 `toml_edit` 换成 `toml`，299 个测试全绿，
  而承诺静默失效、用户的注释被抹掉。**
  **为什么值得做**：它是 **`toml_edit` 这个依赖的唯一理由**（D11 明说「代价是多一个依赖」），
  而北极星①是「更少依赖」——**一个理由未被验证的依赖，正是未来「最小化」时第一个被清掉的
  东西**；且损失**静默且不可逆**。补法只有一条反向断言的距离：**只断言「新条目在」会双向通过，
  只有断言「旧注释还在」才能区分 `toml_edit` 与 `toml`。**
- **J6（建议只改文档）**：决策记录 **D9** 只记了「`web` 把『收到任意 HTTP 响应』判为业务失败」，
  没记 **MCP 来源把 429/5xx 判为连接类**这条**有意的不对称**，以及它背后的原则
  （**来源只有一个端点时，一次失败才有「来源健康」的信息量**）。两侧都被测试锁住
  （`mcp_http.rs:989-1011`、`web.rs:639`），**所以行为不会漂移**；缺口只在决策记录——
  后来者读到 D4 + D9 可能把两个来源「统一」，**测试会拦住，但会被拦在一个已经改坏的提交上**。

**同轮核实的三项「没问题」**（已记入 §9）：`D1`（全仓库 `Cargo.toml` 无 `crate-type`/`cdylib`，
故「不做动态库插件」成立）、`D10`（`crates/rsagent-agent/src/event.rs:15-22` 确实是
`#[serde(tag = "type", rename_all = "camelCase", rename_all_fields = "camelCase")]`，
与 D10 描述的「内部标签 `type` + camelCase」逐字吻合）、`D12`
（`crates/rsagent-agent/src/breaker.rs:45` `pub opened_at_unix: Option<u64>` / `:47`
`pub cooldown_secs: u64`，`:251` 用 `Duration::from_secs(report.cooldown_secs)` 还原、
`:260-261` 用当前墙钟反推已过时间，另有 4 条测试）。

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-28）

**状态**：`git log 8ad7456..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`8ad7456`，代码基线 `91b8580`，契约文档基线 `4912b27`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。

**本轮做了什么**：接着上一轮的 CLI 普查往下走——上一轮只回答了「**有没有**引用」，
这一轮回答「**引用是否真的验到了那个 flag 的效果**」。起点是上一轮留下的一个疑点：
`--temperature` / `--max-tokens` 各有 2 处引用，但其中一处是 `help_lists_the_flags()` 的数组，
另一处是 `cli.rs:304-327` 的 `tuning_flags_are_accepted()`——**它只断言 exit 成功与 stdout 内容，
对两个取值本身没有任何断言**。

**产出（见 §8.9）**：

- **J2**（可立即做，约 10 分钟）：`openai.rs:282-286` 写 `temperature`/`max_tokens` 的四行
  **零断言**，而 Anthropic 的兄弟测试测了。**删掉这四行，299 个测试全绿。** 纯函数单测可补。
- **J3**（建议只改文档）：`--thinking` + `--temperature` 的组合在 OpenAI 侧**没有护栏**，
  Anthropic 侧**有**，而 README 只交代了 Anthropic 那一半。**这是本轮唯一有真实用户影响的一条**
  （对 OpenAI reasoning 模型会得到 400），但评审方**建议不要动代码**——理由见 §8.9，
  三条都指向本项目自己栽过的坑。
- **J4**（观察项）：`Model.reasoning` 只写不读。

**顺带更正评审方自己**：`tuning_flags_are_accepted` 这个测试名**是诚实的**（它说的是
「accepted」，不是「applied」），所以这**不是**「测试因错误原因通过」——
上一轮 D3 修掉的那类问题不包含它。**缺口是「没有人测 applied」，不是「测试骗人」。**
这个区分值得记住：**名字准确的弱测试是缺口，名字不准确的弱测试才是缺陷。**

### 上一轮（空闲轮 · **两条基线均未变**）复评记录（2026-11-27）

**状态**：`git log 0bb9459..HEAD` **为空**——自上次评审提交起零新提交；HEAD 就是评审方自己的
`0bb9459`，代码基线 `91b8580`，工作区只有 `.workbuddy/` 未跟踪文件。
按 §5 规则**未重跑四道门禁、未改契约文档**。

**本轮做了什么**：没有改动可核，于是把空闲轮用于**一个此前没试过的角度**——
不再沿「文档承诺 vs 实际」挖（那条线已挖了十几轮），而是**普查「哪些已文档化的 CLI 界面
从来没被验过」**。方法是：取 `--help` 的真实界面 → 统计每个 flag 在全部 `tests\*.rs` 里的
引用 → **逐条回读引用上下文**（因为 `help_lists_the_flags()` 这类「断言 flag 出现在 help 里」
的引用会让计数虚高）。

**产出**：**J1**（见 §8.9）——三个 flag 零行为覆盖，其中 `--anthropic` 有 README 明文承诺
（`README.md:121`）且可完全离线测试，已附可直接粘贴的工单。

**同时记入 §9 的三项「核实后没问题」**：`--model` 零引用是合理的（`--faux` 下被忽略）；
「未知 model id → 压缩失效」**不成立**（窗口由 provider 决定）；`.env` 的信任边界与 README 一致。

**方法论副产物**：发现 **`Get-Content` 在本环境会错误解码 UTF-8**（见 §8.9 末尾），
已据此改掉评审方的行号取法。

---

### 上一轮（`91b8580` · **双基线同时移动**）复评记录（2026-11-27）

**这是双基线规则（§5）建立后第一次真正派上用场**：两个基线**同时**移动——
**代码基线** `fe411cf` → **`91b8580`**（H1 的 E2E），
**契约文档基线** `bb94eb4` → **`4912b27`**（G2 的措辞）。
**若仍用旧口径，G2 那一半会被报成「无改动」而漏掉**——正是上一轮预言的失败模式。

**四道门禁在 `91b8580` 上全量重跑**：fmt ✅ 干净 · clippy 0 警告 · **test 299 / 299** · doc 0 告警。

**✅ G2 已修复并核实（`4912b27`）**：全称断言
「Where `Arc` does appear, **the sharing is real** — for example …」**被整句删除**，
改为「**`Arc` is used for** the cancel flag (`cancel.rs`), …, and the subprocess drain buffer」。
**只留例子，没有任何关于「全树现状」的断言。** `git diff` 显示本轮**只动 `AGENTS.md`**，
`agent.rs:30` 的 `HealthProbe` 原样保留 `Arc`——**「只改措辞、不改代码」的建议被完整采纳**
（它是 Semver 公开 API，`STABILITY.md:46`）。详见 §8.6。

**✅ H1 已修复并核实（`91b8580`）**：`crates/rsagent/tests/cli.rs` +64 行，新增两个 E2E，
测试数 297 → **299**。评审方逐行回读，并**独立核验了「测试不可能空转通过」**：
`--cwd` 测试的哨兵只写在 `<dir>/AGENTS.md`，而进程从 `cli.rs:13-20` 建的**空临时目录**
`default_cwd()` 启动，**哨兵只可能来自 `--cwd`**；`--verbose` 测试**自带阴性控件**，
且断言 stdout **恰好等于** `"(faux) you said: hi\n"`。详见 §8.7。

**另核实 `docs/ARCHITECTURE.md` +8**（本次契约文档的第三处改动）：它新增一段指向
`AGENTS.md` *Architecture rules* 的双语指针，其中英文写作「**`Arc` only where sharing is real**」。
**这不是 G2 复发**——那是**规定**（「只在确有共享处用 `Arc`」），不是对**全树现状**的描述；
**规定不会腐烂，快照才会**。其链接 `../AGENTS.md` 亦解析成功（`tests/docs.rs` 全绿）。

**流程上的好消息**：执行方已把**双基线规则**写进自己的记录并主动引用（「见 §5 双基线」、
「文档改动也能让测试变红，故不能一条都不跑」），并为 H1 两个测试**主动附了 A/B 证据**。
**上一轮修正的流程缺陷，已经变成双方的共同实践。**

---

### 上一轮（`fe411cf` · 代码基线未变，仅 `AGENTS.md` 变动）复评记录

**代码基线未变**（`fe411cf`），本轮的改动**只有 `AGENTS.md`**（`bb94eb4`）。按 §5 新增的
**双基线**口径，这一轮做**文档复评**，**不重跑四道门禁**（`crates/` 未动，297 通过的结果仍成立），
但**另跑了文档相关测试**：`cargo test --locked -p rsagent --test docs` → ✅ **2 passed / 0 failed**。

> **⚠️ 这条「但书」是当场补上的**：评审方起初把规则写成「文档改动不跑任何测试」，
> 随即发现 `crates/rsagent/tests/docs.rs:80` 的 `every_relative_markdown_link_resolves()`
> **会遍历仓库根下每个 markdown 文件**——**改文档同样能让测试变红**。
> 于是规则补成「跳过 fmt/clippy/doc，但**必须**跑 `--test docs`」。**新规则自己在几分钟内被验伪了一次。**

**✅ G1 已修复并核实 —— 采用方案 (a)，逐处对上：**

- **措辞改动**（`bb94eb4`，`AGENTS.md` 规则 2）：

  > 原：`In this tree Arc appears only where sharing is real: the cancel flag (cancel.rs), the per-source circuit breaker, and the optional memory store.`
  > 新：`Where Arc does appear, the sharing is real — for example the cancel flag (cancel.rs), the per-source circuit breaker, the optional memory store, the provider registry (provider.rs), and the subprocess drain buffer (sources/subprocess.rs, shared by two spawned tasks and the parent).`

- **封闭性去掉了**（`only` → `for example`），且**我点名的两处缺项都补上了**
  （`provider.rs` 注册表、`subprocess.rs` 排空缓冲）——**正是推荐的方案 (a)**。
- **评审方逐处回读代码，文中五个例子全部命中**：`cancel.rs:13,14`；五个来源各自的
  `breaker` 字段（`local.rs:55`、`web.rs:113`、`skill.rs:108`、`mcp_http.rs:379`、
  `mcp_stdio.rs:376`）；`agent.rs:98` + `tool.rs:38`；`provider.rs:133,155`；
  `subprocess.rs:148`。
- 执行方另**独立做了全树 `Arc<` 扫描**（自称「30+ 处，全部为真实共享」）。评审方复扫：
  **非测试共 33 处**，**数量属实**；其中 **32 处确为真实共享，1 处存疑** → 即 G2。

**🆕 G2（本轮新发现，低优先级、可争议）**：见 §8.6。

**⚠️ 流程修正——本轮最重要的一条，比 G1/G2 本身更要紧**：评审方自己的基线口径
`crates/ .github/ deny.toml` **看不见 `AGENTS.md`**，而 G1 的修复恰好只改 `AGENTS.md`。
**若照旧规则字面执行，本轮会报告「基线未变 → 不改文档」，
从而跳过当时唯一的未完成项，且永远不会有人发现。**
已改为**双基线**（见 §5）。这是本项目**第二次修正基线口径**
（第一次是 D4 的 CI-only 改动）——两次都是**检测器对它所检测的对象是盲的**。

### 上一轮（`fe411cf`）复评记录

**核实结论：C1 / C2 / F1 / F2 四项全部完成并核实；队列清空。新增一条规范自查发现（G1）。**

| 项 | 提交 | 核实要点 |
| --- | --- | --- |
| C1 | `d632905` | 新增 `SourceHealth::NotChecked`（类型级区分）；`report()` 把它计为**健康**（不计问题）；**并额外省略工具数**——因为「工具数是未知而非 0」。模式用 `SourceMode` **enum** 而非 bool。 |
| C2 | `9ca215a` | `DISTILL_QUIET_TURNS = 5` + 轮次计数；只加频率门，未动 D16 的存储约定。 |
| F1 | `0a4ed7b` | 四个测试名与建议**逐一对应**，全部用 `faux` + 现有 harness，**无新依赖**。 |
| F2 | `fe411cf` | 每回合只渲染一次 system prompt，以 `&str` 传下去——正是方案 (a)。 |

**🆕 G1（本轮新发现）**：执行方把四条架构规则写进 `AGENTS.md`（`aeb5d8b`）。
**新增规范本身就是一批「文档承诺」**，故逐条回读核实：**三条成立，规则 2 的「only」不成立**
——`Arc` 除它列举的三处外还有至少四处（`provider.rs` 注册表、`subprocess.rs` 排空缓冲、
`agent.rs` 的 `HealthProbe`、`faux.rs`），**且每处都是真实共享**。
风险不在措辞：读者会以为「清单外出现 `Arc` 即违规」，最可能误伤 `subprocess.rs`
那处**必需**的 `Arc<StdMutex<OutputBuffer>>`（两个 spawn 的排空任务与父级共享缓冲）。

**护栏复核**：无新增依赖声明、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。✅

**🎉 队列状态**：A 5/5、B 5/5、D 9/9、E 7/7、C1+C2、F1+F2 **全部完成**。
**仅新增 G1 一条**（10 分钟改措辞）。

### 本轮（`0f6c562`）复评记录

**核实结论：E1–E7 + D5 八项全部完成，质量高；E7 执行方的判断优于评审方建议。**

八项逐条核实见 §8 末尾的合并核实表。三点最值得记录：

1. **E7：执行方否定了评审方的推荐，而且它是对的。** 评审方推荐把 conformance 检查扩到
   来源工具（选项 b），执行方选 (a) 收窄声明，理由是**审批/命名检查基于「名字」，不适用于
   服务端自报的工具**——MCP 工具名来自远端，`snake_case` 规则不能强加。**评审方接受并承认
   (b) 部分有误。**
2. **D5 的一个平台细节评审方没想到**：执行方用 `has_root()` 而非 `is_absolute()`——
   **Windows 上 `/opt/team` 有 root 但不是 "absolute"**，用后者会误判。
3. **E3 用排除法**判断哪些错误只结束回合，使未来新增的 `AgentError` 变体**默认致命**——
   non_exhaustive 下的安全方向。

**🆕 安全修复（非评审方提出，由 CI 抓到）**：`24106d4` 把 `url` 2.5.8 → 2.5.9，
修 RUSTSEC-2026-0592（`Url::origin()` 对嵌套 `blob:` URL 无深度递归 → 栈溢出 abort，
`catch_unwind` 抓不到）。**这是 D4 的 `audit` job 上线几天内抓到的真实漏洞**——
`url` 是间接依赖，没有该 job 不会有人知道。

**护栏复核**：无新增依赖声明、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。✅

**队列状态**：A 5/5、B 5/5、D 9/9、E 7/7 全部完成。**仅剩 C1 + C2**（已决策，待执行）。

### 本轮（`a27c91c`）复评记录

**核实结论：D4 完成，六项 CI 加固全部落地，且经远端验证。**

| 项 | 核实要点 |
| --- | --- |
| `permissions: contents: read` | ✓ workflow 级 |
| actions 按 SHA 固定 | ✓ 全部 `uses:` 为 `@` + 40 位 SHA，**且保留 `# v4`/`# stable`/`# v2.1.3` 版本注释** |
| `timeout-minutes: 30` | ✓ 5 个 job 各一处，**注释直接引用 H4**（「子进程攥着管道」正是它要防的挂死） |
| `concurrency` | ✓ `group` + `cancel-in-progress: true` |
| `cargo-deny` | ✓ 新增 `Audit` job + `deny.toml`（只配 `[advisories]`，**明确不臆断许可证策略**） |
| 真正运行 examples | ✓ 新增 `Examples` job 跑全部 4 个 README 宣传的示例 |

**`deny.toml` 的分寸值得记录**：它只配置 CI 实际检查的 `[advisories]`，并在注释里明确声明
不臆断 `licenses`/`bans`/`sources` 的策略（「a project decision, not something to guess
here」）。**许可证白名单是项目负责人的选择，不是一个 CI 加固任务该顺手定下的**——执行方
正确地没有越界。

**最强证据是远端验证**：`a27c91c` 上 **7/7 job 全绿**（含新增的 `Audit` 与 `Examples`）——
说明新 CI 不只是语法正确，而是真的能跑通。

**⚠️ 评审方本轮差点漏审 D4，已修正规则**：D4 只改 `.github/workflows/ci.yml` 与新增
`deny.toml`，**没有碰 `crates/`**，因此旧的基线口径 `git log -1 -- crates/` 返回的仍是
`3270e5b`——**按旧规则这一整轮会被判为「无代码改动」而跳过**。§5 已改为
`git log -1 -- crates/ .github/ deny.toml`。**CI workflow 是「项目怎么被验证」的定义，
`deny.toml` 是依赖安全策略，二者与 `crates/` 同等重要，只是恰好不在 `crates/` 下。**

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。✅

**🏁 里程碑**：**CI 从「只跑四道门禁」变成一道真正的防线**。

### 上一轮（`3270e5b`）复评记录

**核实结论：D3 完成，三项修法都优于建议。**

| 项 | 核实要点 |
| --- | --- |
| 颜色测试 | 把判定抽成**纯函数** `Palette::decide(choice, no_color_env, stdout_is_tty)`，用**真值表**单测钉住（三者各自必要）。**并把子进程测试重命名为 `piped_output_has_no_escapes`——名字现在与实际一致**，原问题不只是空转，还有名字在撒谎。 |
| 测试隔离 | `OnceLock` 缓存空临时目录 + `current_dir` + `env_remove("RSAGENT_USER_CONFIG")`。**附 A/B 实测**证明修复必要：构造会污染测试的 user config，隔离时 61/61 通过、未隔离时只列出 1 个工具。 |
| mcp-stdio | 静默 `return` → `expect` 硬失败；查找方式从固定 `parent().parent()` 改为**逐级向上找同级 `examples/`**——固定深度在 `build/<crate>/<hash>/out/` 下找不到，**那正是它一直静默跳过、没人发现的原因**。 |

**为什么这轮值得记录**：D3 修的是**测试本身的诚实性**。一个「因错误原因通过」的测试比没有
测试更糟——它给人虚假的安全感。执行方不只是让它们变红，而是**先让名字与实际一致**，
再让断言真正有区分度。**这与 D1 的负向对照、D7 的双向检查是同一种素养**：确保「通过」
意味着「正确」，而不是「没测到」。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。新增一处**带 reason** 的 `#[expect]`，符合 AGENTS.md。✅

**🏁 里程碑**：**测试不再有「因错误原因通过」的**。测试数 278 → 279。

### 上一轮（`466515d`）复评记录

**核实结论：D7、D8、D9 三项全部通过；D7 的做法比评审方建议的更强。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| D8 | `a326913` | 4 处断链按建议改好。**评审方复跑全仓库链接检查：0 处断链。** |
| D9 | `9b53edb` | 采用建议的方案 (a)：改 README 措辞、**不动行为**，并补了一段说明**为什么 abort 退 0 是故意的**——比「只改那一行」更好，它解释了设计意图。 |
| D7 | `466515d` | 正文改为「就是 `pub use` 的那组名字——不多不少」；表格按用途分组**列全 79 项**；新建 `tests/docs.rs` 做**双向**校验。**评审方独立复核：表中 26 + 53 = 79 项，与实际导出完全一致。** |

**D7 为何是本轮亮点**：评审方建议「正文与表格口径一致 + `#[doc(hidden)]` + CI 检查」，
执行方全部做到，并**把检查做成了双向**——「表里多的」和「代码里多的」都报错。
**双向是关键**：单向检查会漏掉「表里写了个不存在的名字」，而且**双向让测试不可能空转**
（任一解析器返回空集，另一方向立刻非空而失败）。所以「测试通过」本身证明了两个集合
**都非空且相等**。执行方还说明它手工验证过测试在两种方向下都会红。

**这一改的意义**：D7 之前，「公开 API 是什么」有**两个答案**；现在**正文、表格、代码三者由
测试锁在一起**，规则从「文档里的君子协定」变成**「CI 会拦你」**——正是本项目
`tool_conformance.rs` 一直在用的思路。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。`#[doc(hidden)]` 逃生口已建但**当前未被使用**（表已列全）。✅

**🏁 里程碑**：**契约文档本身不再能悄悄漂移**。D7 让「表 = 契约」可执行，D8 让 markdown
断链永久免疫（两者都在同一个 `tests/docs.rs` 里）。测试数 276 → 278。

### 上一轮（`d7919c2`）复评记录

**核实结论：D1、D2 完成，测试质量高于要求；并发现一个由执行方主动指出的契约不符（D9）。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| D1 | `9506b4a` | 5 个新测试与我建议的用例一一对应（第 5 条由既有测试覆盖，**未重复添加**）。为解锁测试新增 `--faux-tool`（公开 CLI 标志，已同步 README + CHANGELOG，实现是一个参数 + 两个纯函数，符合护栏 #1/#2）。 |
| D2 | `d7919c2` | 4 个新测试覆盖退出码 0/1/2 与「`--json` 不改退出码、只改呈现」这条此前无人验证的承诺。**执行方主动核实了 `abort` 的行为并留作观察**，未为凑测试而改行为。 |

**D1 里质量最高的测试是 `allow_network_permits_a_web_tool`**，因为它带了**负向对照**：
先断言 `--allow network` 放行，**再用不带类别的同一调用断言被拒**，并在注释里写明「proving
the assertion above is sensitive to the category rather than passing for another reason」。
**这正是让测试从「跑得过」变成「有意义」的关键**——一个恒真的断言也能通过测试。这条确实
锁住了 A1：若 `permission()` 退回 `Exec`，它必红。

**执行方在 D2 里做对的一件小事值得记录**：它发现 `abort` 退 0 与 README 措辞有出入后，
**没有先写一个「abort 应退 1」的测试**，而是先回读 `agent.rs` 确认语义、发现需要新依赖
（护栏禁止）后放弃加测试并留作观察。**如果反过来先写测试，就会把一个未定行为固化成「规格」。**
评审方已把那个观察**核实并提升为独立条目 D9**，以免随 D2 完成被埋掉。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码 `#[cfg]`、无 `unsafe`/`TODO`、
无无关重构。✅

**🏁 里程碑**：**契约性行为首次有了端到端回归保护**。此前 README 自述「审批是唯一防线」、
退出码被 STABILITY 列为 Semver 契约，却**零 E2E 覆盖**——这是评审方此前指出的**唯一结构性
缺口**，现已关闭。测试数 267 → 276。

### 上一轮（`68f7a8a`）复评记录

**核实结论：B4、B5 全部完成。B5 是 B 组质量最高的一修。B 组 5/5 收尾。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| B4 | `2823117` | `retryable_status` = `408 \| 429 \| 500..=599`（409 移除，408 补入）；`Retry-After` 支持秒数与 IMF-fixdate；equal jitter 落在 `[50%,100%]`，`hint` 取下限，`MAX_BACKOFF = 60s` 封顶。**评审方预审的两条观察全部采纳**（注释写明只支持 IMF-fixdate；`jitter_seed` 混入原子计数器）。 |
| B5 | `68f7a8a` | `failed: bool` 短路（`handle_chunk`/`finish` 遇错后都返回空，不再补发成功 `Done`）——**与 H1 在 Anthropic 的修法同构**；截断检测 `finish_reason.is_none() && has_tool_call` → `Error`；**并补了反向测试**「纯文本流缺 `finish_reason` 仍正常 `Stop`」。 |

**B5 为何是本轮最佳**：三点同时做到——① 根因定位准（不是「见缺字段就报错」，而是区分
「有 tool call 的截断」与「无 tool call 的合法纯文本流」）；② 修法与既有模式一致（复用 H1
的 `failed` 短路，同一根因在两家 provider 用同一模式消除）；③ **边界测试完整**，第三个
测试专门防过度修正。这说明执行方理解了修复的**适用范围**，而不只是让报错消失。

**B4 为何值得记录**：评审方给的两条**非阻塞**观察，执行方**两条都采纳**了。通常这类
「顺手建议」会被忽略；全部落地说明执行方在认真对待评审意见，而不是只做「必须做的部分」。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码 `#[cfg]`、无 `unsafe`/`TODO`、无无关重构。✅

**🏁 里程碑**：H1、B1、B2、B3、B5 这五条「静默给错结果 / 永久卡住」类缺陷**已全部关闭**。
这是本项目最危险的一类问题，到本轮为止**已清空**。

### 上一轮（`bd294ff`）复评记录

**核实结论：B1、B2、B3 全部完成，三项都**恰好**按建议落地；B1 的两条建议一条被采纳、
一条被有理有据地拒绝。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| B1 | `c427a3b` | `MAX_TOOL_PAGES = 100` 封顶分页；`request()`/`find_event_response()` **跳过**带 `method` 的消息而非报错（正确：真响应可能在后）；`read_result()` 对裸 body 的请求报错并**注释写明归 Transport 的理由**。4 个测试对准原问题。 |
| B2 | `792a768` | `429 \|\| 5xx` → `CallError::Transport`（喂熔断器），4xx 仍走 body 保持业务失败——**正是评审方建议的折中**。测试用 `threshold: 1` 断言熔断器真的打开。 |
| B3 | `bd294ff` | 新增 `READ_TIMEOUT = 120s`，客户端加 `.read_timeout(...)`，并**明确保留「不设整请求超时」**（避免误杀长回答）——正是建议里强调的关键点。新增 `with_read_timeout` 供测试，测试文件 `stream_timeout.rs` 断言「停发的流以错误结束而非挂死」。 |

**B1 的两条建议**：①「注释写明 `Transport` 而非 `Protocol` 的理由」→ **已采纳**；
②「给 server→client 请求加日志」→ **未采纳，理由充分**：MCP 传输层当前没有日志通道，
为一条合规服务器不会触发的路径新引入通道违背北极星①④。**评审方接受**——这是建议被
有理有据地拒绝的正面例子，说明执行方在按北极星判断而非机械照做。

**B2 值得表扬的一点**：它没有把「非 2xx 一律判连接类」（评审方给的粗方案），而是精确到
`429 | 5xx`，保留了「4xx 由请求本身引起 → 仍是业务失败」的区分。这比建议更细。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码 `#[cfg]`、无 `unsafe`/`TODO`、无无关重构。✅

### 上一轮（`75eb483`）复评记录

**核实结论：A4、A5 全部完成，修法与建议一致。A 组 5/5 收尾。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| A4 | `ab178bc` | `render.rs` 新增 `write_thinking`：`OutputMode::OneShot` 时走 `eprint!`，其余走 `print!`。**额外做对了两件事**：① 新增 `thinking_open` 状态，让换行在**开启它的那条流**上收尾（否则 stderr 的推理行会被 stdout 的 `println!` 错误闭合）；② 让 `--faux` 在 `--thinking` 下真的产出一个 reasoning 块，使离线示例**真的走到**该路径，测试才有意义。 |
| A5 | `75eb483` | `report()` 改为返回 `bool`（是否健康）；`problems` 汇总**三类**：配置读取/解析告警、来源加载失败、`Unhealthy` 来源；任一 >0 即 `doctor_result` 报错退非零。**`#[non_exhaustive]` 的未知健康值被计为「问题」而非「通过」**——保守且正确。 |

**A4 的亮点**：这个修复的难点不在「把 `print!` 换成 `eprint!`」，而在**换行归属**——推理
输出与答案输出共用一个渲染器，谁开的行谁闭合。执行方用 `thinking_open` 显式跟踪，说明是
想清楚了而不是碰巧对的。同时把 faux provider 补上 reasoning 块，让测试能真正断言 stdout/stderr
的分工，而不是只断言「函数被调用」。

**A5 的亮点**：把「配置解析失败」也计入问题。修之前，一个拼错的 `rsagent.toml` 会被静默
忽略、落回内置来源、`doctor` 绿灯——**文档承诺的 CI gate 在最需要它的场景下失效**。现在
配置错误会红。未知健康值判为失败同样是正确的保守选择。

**护栏复核**：无新增依赖、无 `#[allow]`、无业务代码 `#[cfg]`、无 `unsafe`/`TODO`、无无关重构。✅

### 评审期间的并发改动（流程观察）

本轮评审进行中，执行方**并发开始了 B1**（未提交的 `mcp_http.rs`/`mcp_stdio.rs` 改动）。
后果：评审方的一次门禁读数**混入 WIP**，得到 256 而非已提交状态的 254。

- **评审方处理**：以**已提交基线** `75eb483` 为准复核，未触碰执行方的工作区。
- **WIP 内容（只读观察）**：正是 B1 的两项——按 `method` 字段区分 server→client 请求与响应
  （避免把请求当响应读出 `null` 空成功），以及 `MAX_TOOL_PAGES = 100` 分页上限。方向正确。
- **建议**：评审期间尽量不留长时间未提交的改动；若要边做边存，先提交 WIP 或使用分支。
  评审方今后会在报告里同时记录 HEAD 与工作区是否干净，以便区分。

### 上一轮（`e1906b5`）复评记录

**核实结论：A1、A2、A3 全部完成，修法与建议一致，质量高。**

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| A1 | `cf67bf8` | 5 个来源全部显式声明：`web`/`mcp_http`/`mcp_stdio` → `Network`，`local`/`skill` → `Exec`。新增 5 个测试逐一断言类别。**恰好是我建议的映射。** |
| A2 | `9029cc3` | `record_success` 改为按状态分派（`Closed`/`HalfOpen` → 关闭；`Open` → **忽略**晚到的成功）；新增 `probe_started_at` 字段；`allows()` 与 `effective()` **都**处理了废弃探测的再武装。新增 2 个测试。 |
| A3 | `e1906b5` | `read_file` 改用 `split_inclusive('\n')` 且只剥 `\n`，保留 `\r`；新增 `read_file_output_edits_a_crlf_file` 端到端测试（读 CRLF → 贴回 `edit_file` → 断言成功）。 |

**A2 的额外优点**：探测 deadline **复用 `cooldown`** 而非新增 `BreakerPolicy` 字段——既解决了
问题又没扩大公开 API，符合北极星①④。评审方确认 `effective()`（`state()`/`health()` 的数据源）
也做了同样处理，因此**健康显示与实际行为一致**，不会出现「显示半开、实际已可探测」的错位。

**评审方低优先级观察（非缺陷，不要求修）**：探测 deadline 等于 `cooldown`（默认 60s），
因此一个**合法但慢于 60s** 的探测可能被判为废弃并再武装。工具调用通常自带超时且远短于
60s，实际影响可忽略；若将来出现长探测场景，可考虑独立的 `probe_timeout`。

---

## 7. 阶段 2 · 回归保护 —— ✅ 9/9 全部完成

> **本节已收尾（2026-11-24）**：D1–D9 全部完成并核实，见各条目的「评审方核实」记录与 §6 的
> 复评历史。**保留全文以便追溯每条是怎么被拆出来、又是怎么验的**；不再是待办。
>
> **当初为什么单列这一节**：A 组 5/5、B 组 5/5 完成后，「会静默给错结果」与「会永久卡住」
> 两类缺陷已清空（当时评分 9.8），**代码可靠性维度已接近满分**，而剩下的结构性缺口是
> **契约性行为没有回归保护**——README 自述「bash 未沙箱化，审批是唯一防线」，而
> [STABILITY.md](../STABILITY.md) 把「CLI flags and exit codes」列为 Semver 契约，
> 两者却都零 E2E 覆盖。这一节就是那个缺口的施工单，现已闭合。

### D1 · 审批行为的 E2E 覆盖（当时最高优先）

- **状态**：已完成 (9506b4a)

**现状**：`crates/rsagent/tests/cli.rs` 已有 52 个测试，但**没有一个**覆盖审批。
审批是「bash 不沙箱化」这一安全模型下的**唯一防线**，却没有回归保护。

**已核实的行为契约**（写测试前先确认这些就是「正确」）：

| 场景 | 期望行为 | 依据 |
| --- | --- | --- |
| `--print` + 变更类工具，无 `--yes` | **拒绝**（不询问），并提示 `pass --yes or --allow <category>` | `main.rs:604-605`「one-shot `--print` denies them unless `--yes` is given, so automation is never surprised」 |
| 非交互 stdin + 无 `--yes` | **拒绝一切** | `main.rs:1123`「Deny everything (non-interactive without `--yes`)」 |
| `--yes` | 全部放行 | `main.rs:127` |
| `--allow write` | 只放行 `write`，其余仍拒绝/询问 | `main.rs:1131-1142` |
| `--allow network` | 放行 `network`（**修 A1 后** `web`/`mcp-http` 属此类） | A1 `cf67bf8` |
| 交互输入 `y` / `yes` | 放行**本次** | `main.rs:1185` |
| 交互输入 `a` | 放行本次并**记住**（后续不再问） | `main.rs:1186-1187` |
| 交互输入其他/回车 | 拒绝 | `main.rs:1185` 的匹配之外 |
| `--allow <未知类别>` | `exit 2`，并列出合法类别 | `main.rs:1127` |
| 被拒绝的工具 | 以 `ToolExecutionEnd { is_error: true }` 形式回到模型，**不中断 turn** | 需读 `agent.rs` 确认 |

**建议的测试用例**（每条一个 `#[test]`，用 `--faux` 驱动、`--print` 收尾）：

1. `print_without_yes_denies_a_write` —— 让 faux 请求 `write_file`，断言：文件**未**被创建，
   且 stdout/stderr 含 `skipped`/`approval required`。
2. `print_with_yes_runs_a_write` —— 同上但加 `--yes`，断言文件**被**创建。
3. `allow_write_permits_write_but_not_bash` —— `--allow write`，faux 先请求 `bash` 再请求
   `write_file`；断言 `bash` 被拒、`write_file` 成功。
4. `allow_network_permits_a_web_tool` —— 这条**专门锁住 A1 的修复**：`--allow network`
   必须放行 `web` 来源的工具。若有人把 `permission()` 改回 `Exec`，这条会红。
5. `an_unknown_allow_category_exits_2` —— 断言退出码 `2` 且消息含合法类别列表。
6. `interactive_a_remembers_the_decision` —— 用 `stdin` 管道喂 `a\n`，断言后续同类调用
   不再产生 `ToolApprovalRequest` 事件（用 `--json` + `--log` 断言事件流更可靠）。

**注意**：`--print` 下审批**不询问**而是直接拒绝，所以用例 1/3/4 不需要喂 stdin；
用例 6 需要交互，建议用 `--json` 断言事件流而不是解析终端文本。

```
- 状态：已完成 (9506b4a)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 272 通过 / 0 失败（较上轮 +5）
  - cargo doc ...                    → 0 告警
  - 新增测试（crates/rsagent/tests/cli.rs）：
    print_without_yes_denies_a_write、print_with_yes_runs_a_write、
    allow_write_permits_write_but_not_bash、allow_network_permits_a_web_tool、
    interactive_a_remembers_the_decision
- 前置：`--faux` 原先只能回纯文本，**无法从 CLI 驱动工具调用**，审批路径因此测不了。
  为解锁本任务，新增 `--faux-tool <SPEC>`（可重复，`SPEC` = `name` 或 `name:JSON`）：
  每条脚本化一次工具调用，末尾补一条文本回复收尾。`--print` 与 REPL 两种模式都支持
  （REPL 里脚本在首个 prompt 回放一次，队列空了再退回文本）。
- 覆盖情况对照 D1 表：
  - `--print` 无 `--yes` → 拒绝（`skipped write_file: approval required`），文件未落盘；
  - `--yes` → 放行并落盘；
  - `--allow write` → 放行 write、仍拒 bash（exec）；
  - `--allow network` → 放行 web 工具（**锁 A1**：去掉该类别即被拒，证明断言对类别敏感）；
  - 交互输入 `a` → 放行并记住（`--log` 事件流里 `toolApprovalRequest` **恰好 1 条**）。
  - D1 表第 5 条（未知类别 exit 2）**已由既有测试 `an_unknown_permission_category_is_rejected`
    覆盖**，未重复添加。
- 文档同步：README（`--faux-tool` 用法与 flags 表）、CHANGELOG（Added）。
- 说明：本任务的核心是补测试；`--faux-tool` 是为「审批可被离线驱动」而加的最小机制，
  非新抽象（一个 CLI 参数 + 两个纯函数），符合护栏 #1/#2。
```

> **评审方核实（2026-11-20 09:19，已提交状态 `9506b4a`）——✅ 通过，且测试质量高于要求**
>
> 逐条核实：5 个新测试与我建议的用例**一一对应**（1、2、3、4、6），第 5 条如执行方所述
> 已由既有测试覆盖——**没有为了凑数重复添加，这个判断是对的**。
>
> **`allow_network_permits_a_web_tool` 是本轮质量最高的测试**，因为它带了**负向对照**：
> 先用 `--allow network` 断言放行，**再用不带类别的同一调用断言被拒**，并在注释里写明
> 「proving the assertion above is sensitive to the category rather than passing for another
> reason」。**这正是让测试从「跑得过」变成「有意义」的关键**——否则一个恒真的断言也能
> 通过。这条测试确实锁住了 A1：若 `permission()` 退回 `Exec`，它必红。
>
> **`--faux-tool` 的引入经过评审方审查**：它是**新增公开 CLI 标志**（STABILITY 把 CLI
> flags 列为 Semver），因此需要文档同步——执行方已同步 **README（CLI 表 + 用法示例）**与
> **CHANGELOG（Added）**。实现是一个 clap 参数 + 两个纯函数，`requires = "faux"` 约束得当，
> 非法 JSON 退 2 与 `--allow`/`--tools` 的既有约定一致。**评审方认为这是为解锁测试而加的
> 最小机制，不是新抽象，符合护栏 #1/#2。**
>
> 已提交状态实测 **276 通过 / 0 失败**。

### D2 · 退出码的 E2E 覆盖

- **状态**：已完成 (d7919c2)

**契约**（README「Exit codes」节，STABILITY 列为 Semver）：

| 码 | 含义 | 建议用例 |
| --- | --- | --- |
| `0` | 运行完成且模型给出了答案 | `faux_print_runs_a_turn_end_to_end`（**已存在**） |
| `1` | 运行时的模型级失败（网络/提供商错误）**或**触到 turn 上限 | `a_model_error_exits_1`（faux 返回错误）；`hitting_max_turns_exits_1`（`--max-turns 1` + 需要工具的 prompt） |
| `2` | 运行**之前**的用法/配置错误 | `missing_api_key_exits_2`（不带 `--faux` 且无 key）；`a_bad_log_path_exits_2`；`unknown_flag_exits_2`（clap 自带，可省） |

**额外值得锁的两条**（评审方在 §6 记过、但未列为缺陷）：

- `abort` 在 `--print` 下的退出码：当前行为需先确认，**确认后再写测试锁住**（不要先写测试
  去「修正」一个未定行为）。
- `--json` 模式下失败**不改变退出码语义**，而是以 `error` 事件呈现——README 明确承诺
  「`--json` keeps its machine contract」，应有一条测试断言这一点。

```
- 状态：已完成 (d7919c2)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 276 通过 / 0 失败（较上轮 +4）
  - cargo doc ...                    → 0 告警
  - 新增测试（crates/rsagent/tests/cli.rs）：
    a_model_error_exits_1、hitting_max_turns_exits_1、a_bad_log_path_exits_2、
    json_keeps_its_exit_code_on_failure
- 覆盖情况对照 D2 表：
  - `1` 模型级失败：`--print hi --base-url http://127.0.0.1:1/v1`（无 key）→ 连接被拒 → 退 1；
  - `1` 触到 turn 上限：`--max-turns 1` + 一次工具调用 → `MaxTurnsExceeded` → 退 1；
  - `2` `--log` 路径不可用 → 在启动任何来源前 `exit 2`（`could not open log`）；
  - `2` 缺 key 已由既有 `a_print_run_without_an_api_key_exits_nonzero` 覆盖（断言退 2）；
  - `--json` 失败：退 **1**（与 `--print` 一致），并在 stdout 出现 `"stopReason":"error"`
    事件——锁住「机器契约不变、只改呈现方式」。
- `abort` 在 `--print` 下的退出码（D2「额外值得锁」第 1 条）：**已核实**——SIGINT 走
  `agent.rs:400`（`StreamOutcome::Cancelled`）与 `:422`（`StopReason::Aborted`），两处都
  `return Ok(())`，即「abort 不是错误」，故进程退 **0**。**未加测试**：非交互场景下跨平台
  向子进程发 SIGINT 需要新依赖（护栏 #1 禁止），且评审方明确要求「确认后再写、不要先写
  测试去修正未定行为」。**留作观察**：这与 README「`0` = 产出了答案」的措辞略有出入。
```

> **评审方核实（2026-11-20 09:19，已提交状态 `d7919c2`）——✅ 通过**
>
> 4 个新测试与我建议的用例对应（`1` 模型失败、`1` turn 上限、`2` 坏 `--log` 路径、
> `--json` 机器契约），缺 key 一条由既有测试覆盖——**同样没有重复添加**。
>
> **`json_keeps_its_exit_code_on_failure` 尤其有价值**：它锁的是「`--json` **不改**退出码
> 语义，只改呈现方式（stdout 出现 `"stopReason":"error"` 事件）」。这条承诺写在 README 里
> 但此前无人验证，且**很容易在重构中被无意破坏**（把 `--json` 的失败路径单独处理）。
>
> **执行方对 `abort` 的处理值得表扬**：它**没有**为了让测试好写就去改行为，而是先回读
> `agent.rs` 确认实际语义、发现需要新依赖后**放弃加测试并留作观察**，还主动指出这与
> README 措辞有出入。**这恰好遵守了我在 D2 里写的「先确认行为、再写测试」**——如果它反过来
> 先写一个「abort 应退 1」的测试，就会把一个未定行为固化成「规格」。
>
> 那个「措辞有出入」的观察**评审方已核实并提升为独立条目 D9**（`agent.rs:400`/`:422`
> 确认两处都 `return Ok(())`），以免它随 D2 的完成而被埋掉。
>
> 已提交状态实测 **276 通过 / 0 失败**。

### D3 · 修掉空转与不隔离的测试（低成本，可顺手做）

- **状态**：已完成 (3270e5b) · **成本**：约 1 小时

- `no_color_output_has_no_escapes`：在 `Command::output()` 下 stdout 本就不是 TTY，
  `Palette` 早已关闭，**删掉 `--no-color` 也会通过**。应改为直接断言 `NO_COLOR` 环境变量
  的行为，或构造一个伪 TTY。
- `rsagent()` 构造器（`tests/cli.rs:9-11`）**不设 `current_dir`、不清 `RSAGENT_USER_CONFIG`**，
  多个测试会从仓库根加载 `.env`；开发机上一旦有 user config，`tools list` 断言就会红。
  建议：构造器统一 `current_dir` 到临时目录，并显式 `env_remove("RSAGENT_USER_CONFIG")`。
- `mcp-stdio` 示例缺失时测试**静默 `return`**，仍算通过。应显式 skip（如打印原因并
  `return` 前断言文件存在）或先构建 examples。

```
- 状态：已完成 (3270e5b)
- 三处逐条修法：
  1. 颜色测试：把判定抽成可测的 `Palette::decide(choice, no_color_env, stdout_is_tty)`
     （`detect` 只负责采三个输入并转调），新增单元测试
     `color_needs_auto_no_no_color_and_a_tty` 钉住真值表——只有 `Auto` + 无 `NO_COLOR`
     + TTY 才着色，且三者各自必要。子进程测试改名
     `piped_output_has_no_escapes`，明确它钉的是「重定向输出保持干净」，TTY 相关用例
     归单元测试（子进程测试无法呈现 TTY）。
  2. 隔离：`rsagent()` 统一 `current_dir` 到一个按进程缓存的空临时目录（`OnceLock`，
     避免每次调用都新建目录），并 `env_remove("RSAGENT_USER_CONFIG")`。仓库根的
     `.env`/`rsagent.toml` 与开发机 user config 都进不了测试。
  3. mcp-stdio：`mcp_echo_program()` 改为从 `current_exe()` 逐级向上找同级的
     `examples/`（原先固定 `parent().parent()`，在 `build/<crate>/<hash>/out/` 下找不到），
     并把「找不到」从静默 `return` 改成 `expect` 硬失败。`cargo test` 默认会构建
     examples，故普通测试不会误触。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 279 通过 / 0 失败（较上轮 +1：新增颜色真值表单元测试）
  - cargo doc ...                    → 0 告警
  - **隔离 A/B 实测**：构造一个把内置集收窄到只剩 `read_file` 的 user config，
    设 `RSAGENT_USER_CONFIG` 后跑 `-p rsagent --test cli` → **61/61 通过**（隔离生效）；
    同一个 config 直接 `cargo run -- tools list`（未隔离）→ **只列出 1 个工具**，
    证明该 config 确实会污染测试（无 `env_remove` 时相关断言会红）。
```

> **评审方核实（2026-11-20 10:19，已提交状态 `3270e5b`）——✅ 通过，三项修法都优于建议**
>
> **1. 颜色测试——修法比建议更好。** 我建议「直接断言 `NO_COLOR` 行为，或构造伪 TTY」；
> 执行方选了更干净的路：把判定抽成**纯函数** `Palette::decide(choice, no_color_env,
> stdout_is_tty)`（`detect` 只负责采三个输入），再用**真值表**单测钉住——只有
> `Auto` + 无 `NO_COLOR` + TTY 才着色，**且三者各自必要**。
>
> **关键的一点**：它没有简单删掉那个子进程测试，而是**重命名为 `piped_output_has_no_escapes`**
> ——**名字现在与它实际测的东西一致**（它测的是「重定向输出保持干净」，从来不是 `--no-color`）。
> 原测试的问题不只是「空转」，还有**名字在撒谎**；重命名同时修掉了这两点，并在注释里写明
> TTY 相关用例去了哪里。这比删掉它更有价值。
>
> **2. 隔离——完全按建议，且带了 A/B 证明。** `default_cwd()` 用 `OnceLock` 按进程缓存一个
> 空临时目录（避免每个测试都新建），`rsagent()` 统一 `current_dir` 并 `env_remove`。
> 更值得记录的是它做了**隔离 A/B 实测**：构造一个会把内置集收窄到只剩 `read_file` 的 user
> config，证明「设了 `RSAGENT_USER_CONFIG` 时 61/61 仍通过」而「未隔离时只列出 1 个工具」
> ——**这证明修复是必要的，而不只是存在**。与 D1 的负向对照是同一种测试素养。
>
> **3. mcp-stdio——完全按建议，且更健壮。** 除了把静默 `return` 改成 `expect` 硬失败，
> 还把查找方式从固定 `parent().parent()` 改为**逐级向上找同级 `examples/`**——原先的固定深度
> 在 `build/<crate>/<hash>/out/` 布局下找不到，那正是它一直静默跳过、没人发现的原因。
>
> **护栏**：新增一处 `#[expect(clippy::fn_params_excessive_bools, reason = "…")]`——
> **带 reason，符合 AGENTS.md**（禁止用 `#[allow]` 压 lint）。无新依赖、无 `unsafe`。
>
> 已提交状态实测 **279 通过 / 0 失败**。

### D4 · CI 加固（低成本）

> **2026-11-20 06:19 评审方首次实读 `.github/workflows/ci.yml`（70 行）核实本节的建议。**
> 结论：下面三项**确实都还没有**，建议成立；另发现**两个新的加固点**（4、5）。
> 同时确认 CI 与 AGENTS.md 的四道门禁**完全对齐**（`check` 三平台跑 fmt/clippy/test，
> `docs` 跑 `-D warnings` 的 rustdoc，`msrv` 在 1.95.0 上 `cargo check`），这部分无需改动。
>
> **2026-11-20 07:19 补充**：实测四个被 README 宣传为「可运行」的 example，**全部 `exit 0`
> 且输出合理**——承诺成立。但 CI 只编译不执行它们，故新增第 6 条。

- **状态**：已完成 (a27c91c) · **成本**：约 0.5 天
- **已有且正确、不要动的部分**：三平台矩阵（`fail-fast: false`）、`--locked` 全程、
  `RUSTDOCFLAGS: -D warnings`、独立的 MSRV job（1.95.0 固定）。

1. **加 `permissions: contents: read`**（workflow 级）。当前**没有** `permissions` 块，
   因此 `GITHUB_TOKEN` 继承仓库默认权限——若默认是 read-write，一个被投毒的依赖构建脚本
   就多了一分写权限。CI 只需要读代码。
2. **actions 按 commit SHA 固定**。当前全部用浮动 tag：`actions/checkout@v4`、
   `dtolnay/rust-toolchain@stable`、`dtolnay/rust-toolchain@1.95.0`、`Swatinem/rust-cache@v2`。
   上游 tag 被移动或账号被接管时会静默拉到别的代码。改为 `@<sha> # vX.Y.Z` 并保留注释。
3. **加 `cargo-deny` / `cargo-audit` job**。当前没有任何依赖审计——`Cargo.lock` 里
   `reqwest`/`rustls`/`tokio` 这条链一旦出 RUSTSEC 公告，项目不会知道。
4. **🆕 给每个 job 加 `timeout-minutes`**（建议 30）。当前**没有超时**，job 挂住会一直跑到
   GitHub 的 6 小时上限。**这一条与本项目的历史直接相关**：H4 修的正是「子进程攥着管道
   导致 turn 永久挂死」——在那之前，一个这样的测试就足以让 CI 烧掉 6 小时的额度，
   而且表现为「CI 一直转圈」而非「测试失败」，很难排查。
5. **🆕 加 `concurrency` 组**（`group: ${{ github.workflow }}-${{ github.ref }}` +
   `cancel-in-progress: true`）。当前连推两次 main 会并行跑两套三平台矩阵，前一套的结果
   已无意义却仍占额度。
6. **🆕 在 CI 里真正运行 `examples/`**。README 把 4 个 example 宣传为「可直接运行」的
   入口（`headless`、`custom_tool`、`custom_provider`、`end_to_end`），但 CI **只编译
   它们**（`clippy --all-targets`），**从不执行**——运行期回归不会被发现。
   **评审方 2026-11-20 07:19 实测：四个 example 当前全部 `exit 0` 且输出合理**
   （`answer: Hello from a headless agent!` / `word_count -> 4` / `echo: pong` /
   `end_to_end` 完整事件流），所以**承诺现在成立**；本条是为了让它**继续**成立。
   加一个 job 跑这四条命令即可（离线、无需 API key、几秒钟）。

**验收**：改完后 `git push` 一次，确认 5 个 job 仍全绿（`ubuntu` / `macos` / `windows` /
`Docs` / `MSRV`），且 workflow 文件里能搜到 `permissions:`、`timeout-minutes:`、
`concurrency:`、以及 `@` 后跟 40 位十六进制的 action 引用。

```
- 状态：已完成 (a27c91c)
- 六条逐条落地：
  1. workflow 级 `permissions: contents: read`。
  2. 四个 action 全部按 commit SHA 固定（注释保留版本）：
     actions/checkout@11d5960a…（v4）、dtolnay/rust-toolchain@39008827…（stable）、
     dtolnay/rust-toolchain@1961bfc0…（1.95.0）、Swatinem/rust-cache@d1527c8f…（v2）。
  3. 新增 `Audit` job：EmbarkStudios/cargo-deny-action@17aeb3c8…（v2.1.3），
     `command: check advisories`；策略写入新建的 `deny.toml`（`unmaintained = "workspace"`、
     `yanked = "warn"`，只跑 advisories 故无需许可证白名单）。
  4. 每个 job `timeout-minutes: 30`（共 5 处）。
  5. workflow 级 `concurrency: group: ${{ github.workflow }}-${{ github.ref }}` +
     `cancel-in-progress: true`。
  6. 新增 `Examples` job：依次 `cargo run --locked -p rsagent-agent --example
     headless|custom_tool|end_to_end` 与 `-p rsagent-ai --example custom_provider`。
- 本地实测（写进 job 前）：四个 example 全部 `exit 0` 且输出合理（`answer: Hello from a
  headless agent!` / `word_count -> 4` / `end_to_end` 完整事件流 / `echo: pong`）。
- 验收证据：
  - workflow YAML 用 pyyaml 解析通过；`permissions:`×1、`timeout-minutes:`×5、
    `concurrency:`×1；全部 `uses:` 均为 `@` + 40 位十六进制。
  - 门禁（无 Rust 改动，复跑确认未受影响）：fmt 干净 / clippy 0 警告 /
    279 通过 / rustdoc 0 告警。
  - **远端 CI 对 `a27c91c` 7/7 job 全绿**：原 5 个（`ubuntu-latest`/`macos-latest`/
    `windows-latest`/`Docs`/`MSRV (1.95)`）+ 新增 `Audit`、`Examples`，全部 `success`
    （经 check-runs API 核实）。
```

> **评审方核实（2026-11-20 10:49，已提交状态 `a27c91c`）——✅ 通过，六项全部做到**
>
> 逐项复核新 `ci.yml`（126 行）与 `deny.toml`（25 行）：
> `permissions: contents: read` ✓ · 全部 `uses:` 为 `@` + 40 位 SHA **且带 `# v4`/`# stable`
> 等版本注释** ✓ · 5 个 job 各 `timeout-minutes: 30` ✓ · `concurrency` + `cancel-in-progress` ✓ ·
> `Audit` job（`cargo-deny-action`，`check advisories`）✓ · `Examples` job 依次跑 4 个示例 ✓。
>
> **`timeout-minutes` 的注释直接引用了 H4**（「a child process holding a pipe open, as H4
> fixed」）——**这正是评审方给出该建议的理由，执行方把它写进了注释**，后人能看懂为什么是 30 分钟。
>
> **`deny.toml` 的分寸值得表扬**：它只配置 CI 实际检查的 `[advisories]`，并在注释里**明确
> 声明不臆断** `licenses`/`bans`/`sources` 的策略（「a project decision, not something to
> guess here」）。**这正是不越界替项目做决策**——许可证白名单是项目负责人的选择，不是
> 一个 CI 加固任务该顺手定下的。`unmaintained = "workspace"` 只对直接依赖失败、
> `yanked = "warn"` 只提示不失败，两条都给了理由。
>
> **最强证据是远端验证**：`a27c91c` 上 **7/7 job 全绿**（含新增的 `Audit` 与 `Examples`），
> 经 check-runs API 核实——**说明新 CI 不只是语法正确，而是真的能跑通**。
>
> **⚠️ 本轮评审方差点漏审 D4**：`git log -1 -- crates/` 因 D4 只改 `.github/` 与 `deny.toml`
> 而**没有移动**，按旧口径会被判为「无代码改动」。**§5 的基线规则已修正为
> `git log -1 -- crates/ .github/ deny.toml`**，并把这次差点漏审记在案。

### D5 · M6 路径基准（用户可见的静默差异）

- **状态**：已完成 (0f6c562)
- **成本**：约 0.5 天

配置里的相对路径按**进程 cwd** 解析，而不是配置文件目录或 `--cwd`。在 `repo/sub` 下运行
`path = "./skills/team"` 会找错目录并**被静默跳过**。建议以配置文件所在目录为基准，并写进
README。成本约 0.5 天。

```
- 状态：已完成 (0f6c562)
- 实现：`crates/rsagent/src/config.rs` 的 `load_from` 在解析完每个文件后、**合并之前**调用
  新的 `resolve_source_paths(&mut sources, file)`：把每个来源的相对 `path` 与**该文件所在
  目录** join（绝对/带根的路径原样保留）。逐文件解析保证「项目覆盖项按项目文件目录、用户项按
  用户文件目录」——这正是分层语义想要的结果。
- 关键细节：判定用 `Path::has_root()` 而**不是** `is_absolute()`。Windows 上 `/opt/team`
  带根却**不**「绝对」（缺盘符），用 `is_absolute()` 会把它误当相对路径 join 上去（本地实测
  该测试因此在 Windows 失败，改 `has_root()` 后通过）。
- 范围：**只解析 `path`**（`skill` 来源用）。`command`（`local`/`mcp-stdio`）**不**重写——
  它可能是 `PATH` 上的程序名（如 `npx`）。评审方原条目亦只点了 `path`。
- 新增测试（+2）：
  - `a_relative_skill_path_is_resolved_against_its_config_file` —— 项目文件里
    `path = "./skills/team"` → 解析为 `<config_dir>/skills/team`。
  - `an_absolute_path_and_a_command_are_left_untouched` —— 带根 `path` 原样保留，
    `command = "./scripts/tool"` 原样保留。
- A/B 验证：注释掉 `resolve_source_paths` 调用 → 该测试 **FAILED**（`got ./skills/team`，
  期望绝对路径）；恢复后通过。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 289 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
- 文档同步：README 配置示例的 `path` 注释 + 「The `skill` source」节、EXTENSIBILITY.md §3.3、
  CHANGELOG 各记一条。
```

### D6 · C 组两条决策 —— ✅ 已拍板（2026-11-23）

见 §2 的 C1（信任边界 opt-in）与 C2（记忆蒸馏限频）。**负责人已选定**：C1 做「只读命令不
启动进程」；C2 做「每 5 轮最多一条蒸馏笔记」——**执行要点见 §1.5**，此处不再是待办。

### D7 · 🆕 `STABILITY.md` 的公开 API 清单与实际导出**范围不一致**

- **状态**：已完成 (466515d) · **成本**：约 0.5 天 · **影响**：中（契约歧义，与 A1/A5 同类）
- **问题（2026-11-20 06:49 评审方实测计数）**：

  [STABILITY.md](../STABILITY.md) 的**正文**说：

  > A crate's public API is exactly what its crate root re-exports (`pub use`), plus its
  > documented public items.

  但紧随其后的**表格**只列了 **30 项**（`rsagent-ai` 13 + `rsagent-agent` 17），
  而两个 crate root **实际 `pub use` 了 79 项**（26 + 53）。**49 项导出未列入表中**，
  例如：

  | Crate | 已导出但**未**列入 STABILITY 表的（举例） |
  | --- | --- |
  | `rsagent-ai` | `AssistantMessage`、`UserMessage`、`SystemMessage`、`ToolResultMessage`、`Auth`、`EventStream`、`AnthropicProvider`、`OpenAiProvider`、`FauxProvider`、`FauxBlock`、`FauxResponse`、`Modality`、`now_millis` |
  | `rsagent-agent` | `AllowAll`、`DenyAll`、`BreakerPolicy`、`BreakerReport`、`BreakerState`、`CancelToken`、`CatalogError`、`PREFIX_SEPARATOR`、`SourceHealth`、`SourceKind`、`UnhealthySource`、`HealthProbe`、`BuiltinSource`、`LocalSource`、`McpHttpSource`、`McpStdioSource`、`SkillSource`、`WebSource`、`WebSourceConfig`、`builtin_tools`、`memory_tools`、`select_builtin_tools`、各 `*Tool` 类型、`DEFAULT_MEMORY_CAP`、`DEFAULT_RECALL_LIMIT`、`MAX_NOTE_CHARS` |

- **为什么这是缺陷（而非小瑕疵）**：正文与表格对「什么是契约」给出**两个不同答案**。
  读者按表格理解，会认为 `BreakerPolicy`、`SourceHealth`、`WebSourceConfig`、
  `MAX_NOTE_CHARS`、`builtin_tools` 等**不受 semver 保护**、可随意改动；
  而按正文理解，它们**都是**契约的一部分。**这与 A1（`--allow` 类别语义）和 A5（doctor
  的 CI gate 承诺）是同一类问题：文档承诺的边界不清，用户会在关键时刻拿到错误结论。**
  后果是双向的：用户可能依赖了「其实没承诺」的东西，维护者也可能改坏「其实承诺了」的东西。
- **方案（二选一，需先定调）**：
  - **(a) 让表格穷尽**：把 79 项全部列入，按模块分组。诚实但表会很长，且每次新增导出
    都要同步——容易再次漂移。
  - **(b) 让正文与表格口径一致（推荐）**：正文改为「契约 = 本表所列项 + 各 crate 的
    `pub use` 中**在 rustdoc 里带文档**的项」，并在表格加一行说明「未列出的导出按
    `#[doc(hidden)]` 或 `pub(crate)` 处理」。**更彻底的做法**：对不打算承诺的导出加
    `#[doc(hidden)]`，让「是否契约」由代码而非文档表达——**这样两者不可能再漂移**。
- **验收**：选 (b) 时，加一个测试或 CI 检查：`STABILITY.md` 表中列出的名字必须都能在
  对应 crate root 找到（防止表格写了不存在的项）；反之，未列出的导出应带 `#[doc(hidden)]`。
- **关联**：REVIEW.md §5 的「文档承诺与实际行为不符」主题；A1、A5。

```
- 状态：已完成 (466515d)
- 采用 (a) 与 (b) 的合体：让表格穷尽（(a) 的诚实），并把「是否契约」交给代码 + 测试
  （(b) 的「更彻底做法」）——穷尽消除正文/表格的双口径，测试消除 (a) 的漂移风险。
- STABILITY.md「Public API」节重写：
  - 正文改为「契约 = 根 `pub use` 的**全部**名字，减去标 `#[doc(hidden)]` 的」；
  - 表格由 2 行长条目改为按用途分组的 15 行，逐项列出全部 **79** 项
    （`rsagent-ai` 26 + `rsagent-agent` 53），与两个 `lib.rs` 的 `pub use` 一一对应。
- 新增检查（crates/rsagent/tests/docs.rs）：`the_public_api_table_matches_the_crate_roots`
  解析两个 crate root 与表格，断言二者集合**相等**——既查「表列了不存在的项」，也查
  「导出了却未列」；并遵守 `#[doc(hidden)]`（隐藏项从契约集中剔除）。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 278 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
- **检查有效性已实测**（三种情形，均当场还原）：
  1. 表中把 `CancelToken` 误写成 `CancelTokenn` → 失败，同时报
     `exported but not in the table: ["CancelToken"]` 与
     `in the table but not exported: ["CancelTokenn"]`；
  2. 给 `pub use cancel::CancelToken;` 加 `#[doc(hidden)]` 但不改表 → 失败，报
     `in the table but not exported: ["CancelToken"]`（证明逃逸口已接线）；
  3. 两者还原 → 通过。
```

### D8 · 🆕 `STABILITY.md` 有 4 处断链，且都在契约表里

- **状态**：已完成 (a326913) · **成本**：约 5 分钟 · **影响**：中（契约文档的导航在最关键处失效）
- **问题（2026-11-20 08:19 评审方实测）**：对全仓库 17 个 markdown 文件做了相对链接
  完整性检查，**只有 `STABILITY.md` 有断链，共 4 处，且全在「Public API」表内**：

  | 行 | 现在的链接 | 解析结果 | 应为 |
  | --- | --- | --- | --- |
  | 40 | `../README.md#tool-sources-rsagenttoml` | ✗ `..` 逃出仓库 | `README.md#tool-sources-rsagenttoml` |
  | 41 | `../README.md#json-output` | ✗ 同上 | `README.md#json-output` |
  | 42 | `../README.md#event-log` | ✗ 同上 | `README.md#event-log` |
  | 43 | `EXTENSIBILITY.md` | ✗ 实际在 `docs/` | `docs/EXTENSIBILITY.md` |

  （三个锚点本身**是有效的**——评审方已核对 README 的标题，GitHub 的锚点算法会去掉
  `rsagent.toml` 里的点号，故 `#tool-sources-rsagenttoml` 正确。**坏的只是路径前缀**。）

- **根因（推断）**：`STABILITY.md` 现在在**仓库根目录**，但链接是按「它在 `docs/` 里」
  写的。同目录的 `docs/ARCHITECTURE.md`、`docs/EXTENSIBILITY.md` 用 `../README.md`
  **是正确的**（它们确实在 `docs/` 下）。所以很可能是 `STABILITY.md` 从 `docs/` 移到
  根目录时，链接没跟着改。
- **为什么不是小事**：这 4 行是**定义公开契约的那张表**。其中两行（`--json` schema、
  `--log` trace schema）明说「契约在 `README#json-output` / `#event-log`」——**而读者
  从契约文档点不过去**。想确认 `--json` 字段承诺的人，正好在这里被卡住。
- **为什么一直没被发现**：`cargo doc -D warnings` 只校验 **Rust intra-doc 链接**，
  **不校验 markdown 文件之间的链接**。CI 的 `Docs` job 因此对这类断链完全无感。
- **方案**：改 4 处路径前缀即可（`../README.md` → `README.md`；`EXTENSIBILITY.md` →
  `docs/EXTENSIBILITY.md`）。**建议顺带加一条 CI 检查**（几行脚本）：所有 `.md` 里的
  相对链接目标必须存在——这类断链目前没有任何门禁能拦，加一次就永久免疫。
- **验收**：`grep -n "\.\./README" STABILITY.md` 无结果；全仓库 markdown 相对链接检查
  通过。
- **关联**：D7（同一张表的另一个问题：范围不一致）。**两处都在 STABILITY 的契约表里，
  建议一起修。**

```
- 状态：已完成 (a326913)
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 277 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
  - 4 处路径前缀已改（`../README.md`→`README.md` ×3；`EXTENSIBILITY.md`→`docs/EXTENSIBILITY.md`）；
    `grep -n "\.\./README" STABILITY.md` 无结果。
  - 新增检查（crates/rsagent/tests/docs.rs）：`every_relative_markdown_link_resolves`
    遍历仓库全部 `.md`（跳过 target/.git），断言每个相对链接目标存在；跳过代码块、
    外部 URL、`mailto:` 与纯锚点。
  - **检查有效性已实测**：把链接改回 `../README.md` 后该测试失败并报出 3 处（第 4 处
    `EXTENSIBILITY.md` 未一起改，故未报），随后还原。
```

### D9 · 🆕 `abort` 退 0，但 README 说 `0` = 「产出了答案」

- **状态**：已完成 (9b53edb)（**由执行方在 D2 中发现，评审方已核实并独立成条**）
- **成本**：约 10 分钟（改措辞）或约 0.5 天（改行为，若决定改） · **影响**：低中
- **问题（评审方 2026-11-20 09:19 核实）**：README「Exit codes」写

  > `0` — The run finished and the model produced an answer.

  但**被中断的 run 也退 0**，而它**没有产出答案**。代码路径（已回读确认）：
  - `agent.rs:400` — `StreamOutcome::Cancelled => return Ok(())`
  - `agent.rs:422-428` — `if stop_reason == StopReason::Aborted { … return Ok(()) }`

  两处都把「用户中断」当作**成功**返回，于是 `--print` 下退 `0`。**退出码是 STABILITY
  列为 Semver 的契约**，所以这不只是措辞问题。
- **为什么执行方没能加测试**（记录其判断，评审方认同）：非交互场景下跨平台向子进程发
  SIGINT 需要新依赖，**护栏 #1 禁止**；且评审方在 D2 里明确要求「**先确认行为、再写测试**，
  不要先写测试去修正一个未定行为」。执行方遵守了这条并留作观察——**这是正确的处理**。
- **方案（二选一）**：
  - **(a) 改措辞（推荐）**：把 README 的 `0` 改为「the run finished — either the model
    produced an answer, **or the user aborted it**」。**理由**：中断是用户主动行为，不是
    失败；把它算成错误反而会让脚本误判。语义上「完成」比「产出答案」更准确。
  - **(b) 改行为**：让 abort 退 `1`。但这**改变了已发布的退出码语义**（STABILITY 列为
    Semver），且需要先确认 CI/脚本里是否有人依赖 abort 退 0。
- **评审方倾向 (a)**：成本 10 分钟、不动契约行为、消除文档与实现的不一致。
- **验收**：README 的 `0` 一行与 `agent.rs:400`/`:422` 的实际行为一致；若选 (b)，需在
  CHANGELOG 记 Breaking。
- **关联**：D2（同一组退出码契约）、A1/A5/D7/D8（同属「文档承诺 vs 实际」这一类）。

```
- 状态：已完成 (9b53edb)
- 采用方案 (a)（改措辞，不改行为）：
  - README「Exit codes」引导句：`exits non-zero when the run did not produce a usable
    answer` → `when the run failed or was cut short`；
  - 表格 `0` 行：`The run finished and the model produced an answer.` →
    `The run finished: the model produced an answer, or the user aborted it (Ctrl-C).`；
  - 表格后补一句：abort 退 0 是**有意**的（用户主动行为，非失败），脚本不应据此误判。
- 行为未改动（退出码是 Semver 契约）：`agent.rs:400`（`StreamOutcome::Cancelled`）与
  `:422-428`（`StopReason::Aborted`）两处仍 `return Ok(())`。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 277 通过 / 0 失败（无新增测试）
  - cargo doc ...                    → 0 告警
- **未加测试**：abort 行为已写在 `Agent::prompt` 的文档注释里（「A user abort is not an
  error: the run ends with `Ok(())`」），而要端到端锁住它需在流式进行中竞态触发取消
  （`prompt` 会在入口 `cancel.reset()`），或向子进程发 SIGINT（护栏 #1 禁止新依赖）。
  按评审方「先确认行为、再写测试」的要求，此处只改措辞、不加易 flaky 的测试。
```

> **评审方核实（2026-11-20 09:49，已提交状态 `a326913` / `9b53edb` / `466515d`）——✅ 三项全部通过**
>
> **D8（`a326913`）**：4 处链接按建议改好（`../README.md` → `README.md` ×3；
> `EXTENSIBILITY.md` → `docs/EXTENSIBILITY.md`）。**评审方复跑全仓库链接检查：0 处断链。**
>
> **D9（`9b53edb`）**：采用建议的方案 (a)——改措辞、**不动行为**。README 现在写
> 「The run finished: the model produced an answer, **or the user aborted it (`Ctrl-C`)**」，
> 并补了一段说明为什么 abort 退 0 是**故意的**（用户主动行为不是失败，脚本不该被 Ctrl-C 误导）。
> 这是比「只改那一行」更好的处理——**它解释了设计意图，而不只是让文字对上**。
>
> **D7（`466515d`）——本轮的亮点，做法比评审方建议的更强**：
> 评审方建议的是「让正文与表格口径一致 + 给不承诺的导出加 `#[doc(hidden)]` + 加 CI 检查」。
> 执行方全部做到，并**把检查做成了双向**：新建的 `crates/rsagent/tests/docs.rs` 同时解析
> 两个 crate root 的 `pub use` 与 `STABILITY.md` 的表格，**「表里多的」和「代码里多的」都报错**。
>
> **为什么双向是关键**：单向检查（只查「导出了但没列表」）会漏掉「表里写了个不存在的名字」；
> 而且**双向检查让这个测试不可能空转**——若任一解析器返回空集，另一个方向立刻非空而失败。
> 所以「测试通过」本身就证明了两个集合**都非空且相等**，而不是「两边都解析失败所以相等」。
> 执行方还说明它**手工验证过测试在两种方向下都会红**（表打错、或加 `#[doc(hidden)]` 却不改表）。
>
> **评审方独立复核 D7 的结果**：解析 `STABILITY.md` 的 `crate root` 行，得
> **`rsagent-ai` 26 项 + `rsagent-agent` 53 项 = 79 项**，与实际 `pub use` 数量**完全一致**。
>
> **这一改的意义**：D7 之前，「公开 API 是什么」有两个答案（正文说全部导出，表只列 30 项）；
> 现在**正文、表格、代码三者由测试锁在一起**，规则从「文档里的君子协定」变成了
> **「CI 会拦你」**——这正是本项目 `tool_conformance.rs` 一直在用的思路。
> `#[doc(hidden)]` 逃生口已建好但**当前未被使用**（因为表已列全），需要「去承诺」某个名字时
> 才用它。

---

**评审方对阶段 2 的总评**：**D1 是唯一真正重要的一项**——它保护的是「审批是唯一防线」
这个安全模型本身。D2 保护的是已写进 STABILITY 的公开契约。**D7、D8、D9 修的都是
「契约文档本身」**——D7 说错了范围，D8 指不到地方，D9 说漏了一种情况；三者都不影响运行，
但都影响下游用户对「能不能依赖」的判断，且与 A1/A5 同属本项目最高价值的一类缺陷。
D3/D4 是低成本清理。D5 是用户可见的行为修正。
D6 需要你决策。**建议按 D1（✅已完成）→ D2（✅已完成）→ D9 → D7 → D8 → D3/D4 → D5 → D6 推进。**
D9 成本最低（10 分钟）且已核实，适合下一次顺手带上。

---

## 8. 剩余中等项（E1–E4）

> **为什么单列一节**：这四条是 [REVIEW.md](REVIEW.md) §5 里**尚未排期**的发现。它们此前只以
> 「结论」形式存在，执行方拿到的是描述而非任务。本节把它们转成与 A/B 组同样格式的条目：
> 定位到行、给出改法、写明验收。
>
> **2026-11-20 04:19 逐条回读源码重新核实，四条在当前代码里仍然存在**（行号为准）。
> 编号用 E 组，以免与 §2 的 A/B/C 组、§7 的 D 组冲突。

### E1 · M15 · `skill` 的 `command` 可逃出技能目录（**建议优先**）

- **状态**：已完成 (95a6ed0)
- **成本**：约 0.5 天 · **影响**：中高（安全）
- **问题（已验证）**：`crates/rsagent-agent/src/sources/skill.rs:177-181`

  ```rust
  let command = Path::new(&config.command);
  let program = if command.is_absolute() {
      command.to_path_buf()
  } else {
      dir.join(command)          // 没有 canonicalize，也没有 starts_with(dir) 检查
  };
  ```

  `skill.toml` 的 `command` 可以是绝对路径，也可以是含 `../..` 的相对路径。两者都不受技能
  目录约束。**后果**：从别处复制一个 skill 目录过来（或 `git clone` 一个含 skill 的仓库），
  就等于获得「执行任意二进制」的能力——而且 `requires_approval` 默认由该 manifest 自己声明。
- **方案**：解析后 `canonicalize()`，要求结果 `starts_with(canonicalized_dir)`；绝对路径
  若在目录外则拒绝并给出清晰错误。注意 `canonicalize` 要求路径存在，需处理文件不存在的情况
  （报错即可）。**不要**为此新增依赖。
- **验收**：新增单测：manifest 里 `command = "../../evil.sh"` 与 `command = "/bin/sh"`
  （目录外绝对路径）都必须**加载失败**；目录内的 `command = "run.sh"` 仍正常。
- **关联**：REVIEW.md M15。

```
- 状态：已完成 (95a6ed0)
- 实现：`resolve_tool` 在 `program.is_file()` 之后加 `canonicalize()` + `starts_with(root)`
  约束（`crates/rsagent-agent/src/sources/skill.rs`）。`canonicalize` 同时解掉符号链接，
  所以「目录外软链」也一并被拒；文件不存在仍先报原来的清晰错误。未新增任何依赖。
- 新增测试（skill 模块 12 → 14）：
  - a_command_escaping_the_skill_directory_is_refused —— `command = "../evil.sh"`，
    且目标文件**确实存在**（上一层），只有约束能拦住它 → 加载失败，错误含
    "outside the skill directory"。
  - an_absolute_command_outside_the_skill_directory_is_refused —— 指向目录外一个
    真实存在的绝对路径 → 加载失败。目录内的 `command = "run.sh"` 仍由既有测试覆盖正常加载。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 281 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
- 文档同步：README「The `skill` source」+ 模块文档改为「resolved inside the skill folder」，
  并把「command 逃出目录」列入 load-time 校验清单。
```

### E2 · M7 · 外部输出无大小上限

- **状态**：已完成 (cbaba0f)
- **成本**：约 0.5 天 · **影响**：中（内存峰值）
- **问题（已验证）**：`crates/rsagent-agent/src/tools.rs:467`（`SearchTool` 的实现，起点
  `tools.rs:422`）

  ```rust
  let Ok(text) = tokio::fs::read_to_string(&entry_path).await else { … };
  ```

  `search` 把**每个命中文件整份读进内存**再逐行匹配。现有的 32K 截断发生在**完整缓冲之后**，
  对内存峰值没有任何约束——一个几百 MB 的文件（或一个巨大的 `--memory` 文件、一个超大的
  MCP 响应）就能把进程推高。同类问题也在 `sources/subprocess.rs` 的共享缓冲与
  `mcp_http.rs` 的 `response.text()`。
- **方案**：读侧加上限。最小改法：`search` 用一个带上限的读取（`take(limit)` 或先查
  `metadata().len()` 超限则跳过并注明），上限取一个明显大于正常源文件的值（如 8 MiB）。
  `subprocess`/`mcp_http` 的缓冲同理，超限时**截断并标记**而不是继续累积。
- **验收**：新增单测：造一个超过上限的文件 → `search` **不**把它整份读入，且结果里能看到
  「已跳过/已截断」的标记。
- **注意**：不要改变现有 32K **输出**截断的行为——那条是给模型的上下文预算用的，与这里的
  内存上限是两件事。

```
- 状态：已完成 (cbaba0f)
- 实现：给所有「外部输出读入」加 8 MiB 上限（`MAX_BODY_BYTES` / `MAX_OUTPUT_BYTES` /
  `MAX_SEARCH_FILE_BYTES`），超限一律**截断并标记**，不再继续累积：
  - `search`（`tools.rs`）：读前先查 `metadata().len()`，超过 8 MiB 的文件**跳过不读**，
    并把跳过的文件名逐条写进结果（`(skipped N file(s) larger than 8 MiB: …)`）。
  - `bash`（`tools.rs`）与 `subprocess.rs` 的共享缓冲：边读边在 8 MiB 处截断，回退到
    UTF-8 字符边界，结果尾部追加 `… (output truncated at 8 MiB)`；`subprocess` 的 stdout
    被截断时按**连接类**失败上报。
  - `web` / `mcp-http` / `webfetch`：抽出共享的 `sources/http.rs::read_body`，用
    `response.chunk()` 边收边卡上限。`web` 保留头部并标注截断；`mcp-http` 以连接类失败；
    `webfetch` 复用同一函数（原有的私有 `read_capped` 已并入）。
- 新增测试（+3，`agent_loop.rs` 与 `tools.rs` 单测）：
  - search_skips_files_larger_than_the_read_cap —— 造一个 `CAP+1` 字节的稀疏文件，在
    **文件开头**埋入匹配串；断言结果里出现小文件的命中、**不**出现超限文件的命中，且
    超限文件名出现在 `skipped` 标记里。A/B 验证：暂存 `tools.rs` 改动后该测试**失败**
    （超限文件的命中出现），证明约束真的生效。
  - output_beyond_the_cap_is_dropped_and_flagged（subprocess）、
    command_output_beyond_the_cap_is_dropped_and_flagged（bash）—— 断言超限输出被丢弃并打标。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 285 通过 / 0 失败（较上轮 +3）
  - cargo doc ...                    → 0 告警
- 文档同步：README 的 `search`/`glob`、`bash` 表行、`web` 源、`local` 协议四节均注明
  8 MiB 上限与「截断/跳过并标记」的行为。
- 边界：32K **模型可见**输出截断保持不变（那是上下文预算，与本内存上限是两件事）。
```

### E3 · M11 · REPL 遇 `MaxTurnsExceeded`/`NoResult` 会退出且丢会话

- **状态**：已完成 (19e81d1)
- **成本**：约 0.5 天 · **影响**：中（用户可见）
- **问题（已验证）**：`crates/rsagent/src/main.rs:1057-1058`

  ```rust
  match run_prompt(agent, rx, renderer, log, input_text.to_string()).await {
      Ok(()) => {}
      Err(error) if is_model_failure(&error) => {}   // 只有模型级失败被容忍
      Err(error) => return Err(error),               // MaxTurnsExceeded / NoResult 落这里
  }
  if let Some(session) = session.as_deref_mut() {
      session.save(agent, renderer.palette);         // ← 上面 return 时被跳过
  }
  ```

  与 [README](../README.md) 的「REPL never exits on a failed turn」**矛盾**：跑满 `--max-turns`
  或模型没给出结果时，REPL 直接退出，**且这一轮的会话没有保存**——用户丢了整轮对话。
- **方案**：把「可容忍」的判定从「是否模型级失败」放宽为「是否**应当结束会话**」：`MaxTurnsExceeded`
  与 `NoResult` 应打印提示后**继续 REPL**（并把会话存下来）。建议抽一个
  `ends_the_session(&AgentError) -> bool`，只对真正的致命错误返回 `true`——比现在的
  `is_model_failure` 更贴合语义。同时确认 README 的措辞与实际一致。
- **验收**：新增 E2E：`--faux` + `--max-turns 1` + 一个需要工具的 prompt，交互模式下断言
  进程**没有退出**且会话文件已写入。
- **关联**：REVIEW.md M11、§6 的「退出码」契约（`--print` 下退 1 是对的，REPL 下不该退）。

```
- 状态：已完成 (19e81d1)
- 实现：新增 `ends_the_session(&anyhow::Error) -> bool`（`crates/rsagent/src/main.rs`），
  把 REPL 的容忍判定从「是否模型级失败」改成「是否应当结束会话」。三个 turn 级错误
  （`NoResult` / `MaxTurnsExceeded` / `ModelFailed`）都**不**结束会话；其余（含未来新增的
  `#[non_exhaustive]` 变体）按排除法默认致命——这是安全方向。REPL 里对**尚未**由事件报过的
  两个（`NoResult`/`MaxTurnsExceeded`）打印「本轮未完成：…（会话已保留，可继续输入）」，
  `ModelFailed` 仍由 renderer 报，不重复。`--print` 路径**未动**：所有失败运行仍退非零，
  符合 §6 退出码契约。`is_model_failure` 保留（`--print` 仍在用）。
- 新增测试：`the_repl_survives_a_turn_that_hits_the_limit`（`tests/cli.rs`）——`--faux`
  + `--faux-tool read_file:{…}` + `--max-turns 1` + `--session`，stdin 依次喂 prompt 与
  `exit`。断言：进程退 0、stdout 含「本轮未完成」、会话文件含该 prompt。
- A/B 验证：把 `main.rs` 的修复 stash 掉后重跑该测试 → **FAILED，`ExitStatus(1)`**
  （旧行为：REPL 在 `MaxTurnsExceeded` 上直接退出，会话未保存）；恢复后通过。证明这是真
  回归测试，而非恒真。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 282 通过 / 0 失败（较上轮 +1）
  - cargo doc ...                    → 0 告警
- README：第 585 行「the interactive REPL never exits on a failed turn」修复后**变为真**，
  无需改字。
```

### E4 · M4 · `Usage.input` 两家 provider 语义相反

- **状态**：已完成 (d1b22a5)
- **成本**：约 0.5 天 · **影响**：中（成本/用量统计偏低）
- **问题（已验证）**：`Usage`（`crates/rsagent-ai/src/types.rs:71-74`）把 `input` 文档写作
  「Input (prompt) tokens billed for this call」，另有独立的 `cache_read` / `cache_write`。
  但两家填法**相反**：
  - **Anthropic**（`anthropic.rs:392-394`）：`input = input_tokens`——Anthropic 的
    `input_tokens` **不含**缓存命中的部分（它们在 `cache_read_input_tokens` 里）。
    即 `input` 与 `cache_read` **互斥**，总量 = 三者之和。
  - **OpenAI**（`openai.rs:361-376`）：`input = prompt_tokens`——而 `prompt_tokens`
    **包含**缓存命中（`prompt_tokens_details.cached_tokens` 是它的**子集**）。
    即 `input` ⊇ `cache_read`。

  **后果**：任何按 `input + cache_read` 计算总输入量的消费者，在 OpenAI 上会**重复计数**；
  任何只看 `input` 的消费者，在 Anthropic 上会**少算**。开启 prompt cache 后用量与成本
  会明显偏离真实值，而且**不会报错**。
- **方案（二选一，推荐前者）**：
  - **(a) 统一为「互斥」语义**：让 OpenAI 侧填 `input = prompt_tokens - cached_tokens`
    （饱和减），并在 `Usage::input` 的文档里**明确写清**「不含缓存命中的输入 token」。
  - **(b) 统一为「包含」语义**：让 Anthropic 侧 `input = input_tokens + cache_read`。
  - 无论选哪个，**都要把语义写进文档注释**——这正是本条问题的根源：字段文档有歧义。
- **验收**：新增单测：给两家各喂一份带缓存字段的 `usage` JSON，断言归一化后
  `input + cache_read`（或按选定语义）得到同一个总量。
- **关联**：REVIEW.md M4。**注意**：`Usage` 在 STABILITY 的 Semver 表里，改语义属破坏性
  变更，需记 CHANGELOG。

> **评审方补充核实（2026-11-20 12:19）——外部事实已佐证，且影响面已界定**
>
> 本条结论依赖**两处外部 API 语义**（不是仓库内可验证的事实），原先只标「已验证」不够严谨。
> 评审方查证后**两处均得到独立佐证**：
>
> - **OpenAI 的 `prompt_tokens` 确实包含 cached**：一份实现文档明写「The OpenAI shape gives
>   `prompt_tokens` ***including*** cached」（[llm_meter](https://pub.dev/documentation/llm_meter/0.1.0/llm_meter/openAiUsage.html)），
>   另一份指出「OpenAI does NOT surface a separate cache-miss count; you can derive it from
>   `prompt_tokens - prompt_tokens_details.cached_tokens`」（[aiperf](https://raw.githubusercontent.com/ai-dynamo/aiperf/d72160e20957013d6608afcc88ed24100cb27dc5/docs/reference/vendor-usage-fields.md#1)）。
> - **Anthropic 的 `input_tokens` 确实不含 cache**：「Anthropic's reported `input_tokens`
>   excludes both cache-creation and cache-read portions」（[nexus](https://pkg.go.dev/github.com/frankbardon/nexus@v0.32.0/pkg/engine/pricing#1)）；
>   另一处给出同样的修法：「Count total prompt tokens as `input_tokens + cache_creation + cache_read`」
>   （[ruflo PR #4673](https://github.com/ruvnet/ruflo/pull/4673#1)）。
>
> **方案 (a) 与业界做法一致**：上面 aiperf 那条给出的「用 `prompt_tokens - cached_tokens`
> 导出 cache-miss」正是建议 (a) 的做法——**不是评审方臆造的归一化，而是别人也在这么做**。
>
> **影响面已界定：只影响成本/用量统计，不影响上下文管理正确性。** 评审方一度担心
> 「cached token 仍占上下文窗口，若压缩器用 `Usage` 算填充率会触发过晚」，故回读了压缩器：
> `compact_context`（`agent.rs:737`）用的是 `context_budget()`（基于 `model.context_window`）
> 与 `message_chars()`（`agent.rs:1012`）——**基于消息文本的字符估算，完全不读 `Usage`**。
> 因此 cached token 在预算里**已被正确计入**，那个风险**不适用于本项目**。
> **这让 E4 的严重度可以明确为「中偏低」**：它是统计准确性问题，不是功能正确性问题。
>
> **优先级相应下调**：E4 仍值得修（用量/成本是用户可见的数字），但**排在 E1（安全）、
> E3（丢会话）之后**，且比 E5（文档数字）更值得做。

```
- 状态：已完成 (d1b22a5)
- 选定语义：**方案 (a)「互斥」**——`Usage::input` 不含缓存命中，总量 = `input + cache_read
  + cache_write`（与 Anthropic 原生形状一致，也是评审方引用的业界做法）。
- 实现：`crates/rsagent-ai/src/providers/openai.rs` 的 usage 解析改为先取 `cached =
  prompt_tokens_details.cached_tokens`、`prompt = prompt_tokens`，再填
  `input = prompt.saturating_sub(cached)`（**饱和减**，防上游给出 cached > prompt 的畸形值时下溢）。
  `cache_read = cached`、`cache_write = 0`。Anthropic 侧本就互斥，**未改代码**。
- 文档：`crates/rsagent-ai/src/types.rs` 的 `Usage::input` 文档写清「cache-exclusive」，
  给出 `input + cache_read + cache_write` 的完整提示长度口径，并注明 OpenAI 侧已做减法归一。
  CHANGELOG 记一条 **Breaking**（`Usage` 在 STABILITY 的 Semver 表内）。
- 新增测试（+2）：两家各喂一份带缓存字段的 usage JSON，断言归一后**总量一致**——
  - `providers::openai::tests::usage_normalizes_prompt_tokens_to_a_cache_exclusive_input`
    —— `prompt_tokens: 100` + `cached_tokens: 40` → `input == 60`、`cache_read == 40`、
    `input + cache_read == 100`。
  - `providers::anthropic::tests::usage_keeps_cache_reads_separate_from_the_billed_input`
    —— `input_tokens: 60` + `cache_read_input_tokens: 40` → 同为 `input + cache_read == 100`。
- A/B 验证：把 `input` 临时改回旧的 `prompt`（含缓存）→ 该测试 **FAILED**（`left: 100,
  right: 60`）；恢复后通过。证明这是真回归测试。
- 验收证据：
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 287 通过 / 0 失败（较上轮 +2）
  - cargo doc ...                    → 0 告警
- 影响面（沿用评审方核实）：仅成本/用量统计，不影响上下文管理——压缩器用 `message_chars()`
  字符估算，不读 `Usage`。
```

---

### E5 · 🆕 `ARCHITECTURE.md` 里的测试数已过期（230 → 267）

- **状态**：已完成 (efe3758) · **成本**：约 5 分钟 · **影响**：低（文档准确性）
- **问题（2026-11-20 07:49 评审方实测）**：`docs/ARCHITECTURE.md:307` 与 `:310`
  两处都写着

  > `cargo test --workspace` runs **230** tests / 有 **230** 个测试

  而实测为 **267**（`cargo test --workspace --locked` 逐二进制相加）。**偏差 37**，
  即 A/B 两组修复新增的测试都没反映进去。
- **为什么值得修**：`ARCHITECTURE.md` 是新读者的**第一入口**（README 把它列为「三个入口」
  之首）。一个 230 的旧数字会让读者以为测试规模没变，也可能让人误以为自己的检出有问题。
  它不影响运行，但属于「文档与实现不符」——本项目反复出现的那一类。
- **方案**：**建议直接去掉数字**，改成「`cargo test --workspace` 跑一整套读起来像用例的
  测试」，或写「200+ 个测试」。**理由**：硬编码一个每次加测试都会失效的数字，注定再次漂移
  ——本项目已经至少改过一次（EXTENSIBILITY 的记忆里记着「测试数 162→173」）。
  若确实想显示精确数，就让 CI 生成，而不是手写。
- **验收**：`grep -n "230" docs/ARCHITECTURE.md` 无结果；文档里的测试数表述不再是一个
  会随提交失效的常量。
- **顺带核实（已通过）**：同一轮检查了其它计数声称，`EXTENSIBILITY.md` 的「六种 `kind`」
  与 `SourceKind::ALL`（Builtin/Local/McpStdio/McpHttp/Skill/Web）**一致，无需改动**。

```
- 状态：已完成 (efe3758)
- 采用方案：**直接去掉数字**（评审方首选）——不写「230」也不写「200+」，改为不会漂移的表述。
  `docs/ARCHITECTURE.md:307-311`（英/中两处）从
  「runs 230 tests … / 有 230 个测试」改为
  「runs a suite that reads like usage examples … / 跑一整套读起来像用例的测试」。
- 验收证据：
  - `grep -n "230" docs/ARCHITECTURE.md` → **无结果**（exit 1），旧常量已清除。
  - cargo fmt --all --check          → exit 0
  - cargo clippy ... -D warnings     → 0 警告
  - cargo test --workspace --locked  → 287 通过 / 0 失败
  - cargo doc ...                    → 0 告警
- 说明：纯文档改动，无代码路径受影响；门禁全绿以保持一致。
```

---

### E6 · 🆕 决策日志 D15 的论证会诱导 A1 回归

- **状态**：已完成 (9b7fb16) · **成本**：约 15 分钟 · **影响**：**中**（不是措辞问题——它可能让人撤销 A1 的修复）
- **问题（2026-11-20 12:49 评审方实测）**：[EXTENSIBILITY.md](EXTENSIBILITY.md) §7 的
  **D15** 结尾写着：

  > 默认类别取**最严**的 `exec`：未分类的审批工具不会被 `--allow write`/`--allow network`
  > 意外放行

  **这正是 A1 修掉的那个概念错误**：`exec` **不是「最严」**。四个类别之间**不存在全序**——
  `--allow exec` 会**自动放行**一个未分类的工具；若该工具实际是**网络**工具（A1 修之前的
  `web`/`mcp-http`/`mcp-stdio` 就是），那就是**静默的权限放大**，而不是「最严的默认」。

  D15 断言的「不会被 `--allow write`/`--allow network` 放行」**字面上是真的**，但它**只看了
  两个方向**，漏掉了第三个——而漏掉的那个正是出问题的那个。
- **代码侧已修好，文档侧没有**（已核实）：
  - `Tool::permission()` 的默认**仍是** `Permission::Exec`（`tool.rs:264`）——A1 没有改默认值；
  - A1 的做法是让 5 个来源**各自显式声明**：`web`/`mcp_http`/`mcp_stdio` → `Network`，
    `local`/`skill` → `Exec`（已回读确认）。
  - **所以 D15 描述的「靠默认值兜底」已经不成立了**：现在靠的是「每个来源都必须显式分类」。
    D15 没有记录这一点。
- **为什么这是缺陷而不是措辞瑕疵**：决策日志自己的用途写着「记录**为什么不那样做**，
  避免后来者重走」。一个不完整的论证**正好反过来**——后来者读 D15 会学到「默认 `exec` 已经
  最安全」，进而可能认为 A1 给每个来源加显式 `permission()` 是**多余的**，把它们删掉，
  **从而重新引入 A1 修掉的静默权限放大**。**它保护了一个已经被证伪的前提。**
- **方案**：改写 D15 结尾，记录**修正后的理解**，要点：
  1. **四个类别不是全序**，`exec` 不比 `network` 更严——它们是**正交**的副作用类别；
  2. 因此默认值**不能**靠「取最严」来兜底，正确做法是**要求每个来源显式声明**（A1 的做法）；
  3. 默认 `Exec` 现在的角色是「**兜底提醒**」而非「安全保证」——它保证未分类的工具**不会**
     被 `--allow write`/`--allow network` 放行，但**会被 `--allow exec` 放行**，故新增
     需要审批的工具时**必须显式分类**。
  - 若愿意更进一步：可考虑让未显式分类的审批工具**任何 `--allow` 都不放行**（即需要一个
    「未分类」状态），但那是行为变更，**不在本条范围内**；本条只要求把论证写对。
- **验收**：`EXTENSIBILITY.md` 的 D15 不再出现「最严」这一说法；文中明确写出
  「类别正交、须显式分类、默认 `Exec` 会被 `--allow exec` 放行」。
  **§2.4 不变量 4 同样要改**（见上）。
- **⚠️ 同一错误框架出现在两处（2026-11-20 15:49 补充核实）**：不只是 D15。
  [EXTENSIBILITY.md](EXTENSIBILITY.md) **§2.4 不变量 4** 也写着

  > 需要审批的工具 SHOULD 同时用 `Tool::permission()` 声明真实类别……否则默认按**最严的
  > `exec`** 处理

  **两处都要改。** 不变量 4 是「永久有效、对所有改动生效」的规范条款，它里面的错误前提
  比 D15 的决策记录**影响面更大**——因为它正是 A1 那个 bug 的**书面依据**。
- **关联**：A1（`cf67bf8`）、`docs/REVIEW.md` §3.2、**E7**（同一规范的可执行部分覆盖不足）。
  **这是 A1 的文档配套，A1 只修了代码。**
- **优先级说明**：与 E1 同属「审批/隔离模型」这条线，**建议与 E1 一起修**——两者都在保护
  同一个安全模型：E1 管「技能目录逃逸」，E6 管「别把已经修好的权限分类又撤掉」。

```
- 状态：已完成 (9b7fb16)
- 两处都改：
  1. `EXTENSIBILITY.md` §2.4 不变量 4：把「否则默认按最严的 exec 处理」改为「四个类别彼此
     正交、不存在全序——exec 并不比 network 更严；没有一个『天然更安全的默认类别』可以兜底；
     未显式分类会落到默认 exec，不被 --allow write/--allow network 放行，**却会被 --allow exec
     放行**，若实际是网络工具即为静默权限放大（A1 修的正是一例）。默认 exec 是兜底提醒、
     不是安全保证，新增需审批的工具 MUST 显式分类」。
  2. D15 结尾：同样改写，去掉「默认类别取最严的 exec」这一错误论证，改为「正交、无全序；
     --allow exec 会放行未分类工具；安全靠每个来源显式声明，而不是默认值兜底」。
- 验收证据：
  - `grep -n "最严" docs/EXTENSIBILITY.md` → **无结果**（改前 2 处，均在 D15/不变量 4）。
  - 文中已明确写出三要点：类别正交、须显式分类、默认 Exec 会被 `--allow exec` 放行。
  - 门禁：fmt 干净 / clippy 0 警告 / 279 通过 / rustdoc 0 告警（纯文档改动）。
```

---

### E7 · 🆕 §2.4 声称「可执行」，但那个测试只看内置工具

- **状态**：已完成 (9b7fb16)，**采用方案 (a)**（见文末证据；未选 (b) 的理由） · **成本**：约 0.5–1 天 · **影响**：**中高**（这是 A1 能溜过去的原因）
- **问题（2026-11-20 15:49 评审方实测）**：[EXTENSIBILITY.md](EXTENSIBILITY.md) §9 写着

  > `crates/rsagent-agent/tests/tool_conformance.rs` — 本规范 §2.4 的可执行部分

  **这句话把范围说大了。** 该测试的每一处检查都基于 `builtin_tools()`
  （`tests/tool_conformance.rs:9,25,49,97,112,127`），而 `builtin_tools()`
  （`tools.rs`）只含 **8 个内置工具**：`read_file`/`write_file`/`edit_file`/`list_dir`/
  `search`/`glob`/`webfetch`/`bash`。

  **五种来源的工具（`web`/`mcp-http`/`mcp-stdio`/`local`/`skill`）完全不在它的视野内**，
  而它们同样实现 `Tool`、同样受 §2.4 约束。
- **A1 就是证明**：A1 修的是「5 个来源都没实现 `permission()`，全落到默认 `Exec`」——
  **这正是不变量 4 的违反**（「MUST NOT 声明成比实际副作用更宽松的类别」）。而这个自称
  「§2.4 可执行部分」的测试**没有抓到它，因为它从未看过来源工具**。
  **一个把范围说大了的规范声明，会让读者以为有保护而实际没有。**
- **方案（二选一）**：
  - **(a) 把范围写准（最小改法）**：把 §9 那句改成「本规范 §2.4 对**内置工具**的可执行部分」，
    并说明来源工具的一致性检查在各自的来源测试里（`sources/*.rs` 的单元测试）。
  - **(b) 把检查扩到来源工具（推荐）**：让 conformance 测试也能检查来源工具——做法是
    构造一个**含全部来源类型**的 `ToolCatalog`（每种来源用最小 fixture，如 `web` 指向一个
    本地不存在的 URL、`local` 指向一个 `--describe` 输出固定 JSON 的脚本），对展开后的
    **全部工具**跑同一套不变量检查。这样 A1 那类遗漏会被自动拦住。
    - 注意：`builtin_tools()` 是 `pub` 的，但来源需要各自构造；可考虑让 `ToolCatalog`
      提供一个测试辅助，或把「不变量检查」抽成一个接受 `&[Box<dyn Tool>]` 的函数，
      由两个测试分别喂内置集与来源集。**这需要一个新的公共测试辅助点**，故成本略高。
- **验收**：选 (a)：`EXTENSIBILITY.md` 不再声称覆盖全部工具。选 (b)：**人为把某个来源的
  `permission()` 删掉，测试必须变红**（这是唯一的验收方式——像 A1 那样构造回归）。
- **关联**：**A1**（`cf67bf8`）、**E6**（同一条线上的文档与执行缺口）、
  `docs/REVIEW.md` §3.2 与 §7。
- **优先级说明**：**这是 E 组里唯一直接提升「未来发现能力」的一条**。E1/E6 修的是具体问题，
  E7 修的是「**为什么那个问题当初没被发现**」。若只做一条，**建议做 E7 的 (b)**——
  它让同类问题**下次自己变红**，而不是再等一次人工评审。

```
- 状态：已完成 (9b7fb16)，采用方案 (a)
- 改动：
  1. §2.5：把「把 §2.4 里可机检的部分固化成测试」改为明确「覆盖 builtin_tools() 里的**内置
     工具**」，并新增一段说明来源工具（web/mcp-http/mcp-stdio/local/skill）**另计**——它们
     运行期装配、工具名/schema 由来源决定，其 §2.4 一致性（主要是规则 4 的 permission() 类别）
     由各来源自己的模块测试断言（src/sources/*.rs 的 #[cfg(test)]）。
  2. §9：`tool_conformance.rs` 的说明改为「§2.4 对**内置工具**的可执行部分」，并括注来源
     工具一致性所在。
- 验收证据：
  - 文档不再声称覆盖全部工具：§2.5/§9 均限定为「内置工具」，并给出来源工具一致性的位置。
  - **未选 (b) 的理由（记录判断，供评审方复核）**：
    - A1 那类回归**现已被各来源自己的 permission() 断言覆盖**——已回读确认 5 个来源模块各有一处
      `assert_eq!(…permission(), …)`（local/skill → Exec；web/mcp-http/mcp-stdio → Network）。
      (b) 主要是把这份覆盖**集中化**，边际收益低于其成本。
    - (b) 要求「构造含全部来源类型的 ToolCatalog」，而 mcp-http 的构造**必须**有活 HTTP 服务
      （`McpHttpSource::new` 会发 `initialize`），其 mock server 在 `mcp_http.rs` 的私有测试模块里
      有 ~150 行；skill/local 需要跨平台脚本夹具。全部搬到集成测试约 +200–250 行，与
      AGENTS.md 的「Simplicity First / Surgical Changes」相悖。
    - 更根本地：conformance 的审批/顺序检查是**按名字**写的（`must_ask = ["write_file", …]`），
      规则 5 的 snake_case 也**不能**强加给服务端自报的工具名——所以「跑同一套不变量检查」
      对来源工具并不成立；能平移的其实只有 permission() 类别，而它已被上面的模块测试覆盖。
  - 门禁：fmt 干净 / clippy 0 警告 / 279 通过 / rustdoc 0 告警。
```

---

> **评审方核实（2026-11-24 14:00，已提交状态 `0f6c562`）——✅ E1–E7 + D5 八项全部通过**
>
> 逐项回读代码核实：
>
> | 项 | 提交 | 核实要点 |
> | --- | --- | --- |
> | **E1** | `95a6ed0` | `dir.canonicalize()` → `root`，`program.canonicalize()` → `resolved`，`!resolved.starts_with(&root)` 即拒绝，错误信息点名工具/程序/目录；带 `a_command_escaping_the_skill_directory_is_refused`。**完全按建议，无新依赖。** |
> | **E2** | `cbaba0f` | 新增 `sources/http.rs`：`MAX_BODY_BYTES = 8 MiB` + `read_body(max_bytes)`，被 `web.rs` 与 `mcp_http.rs` **两个调用方**共用——**恰好满足 rule of two**，不是空转抽象。 |
> | **E3** | `19e81d1` | 新增 `ends_the_session(error)`：模型错误/无结果/触上限三种**只结束本回合**，其余致命。**用排除法**，故未来新增的 `AgentError` 变体**默认致命**——non_exhaustive 下的安全方向，与 A5「未知健康计为问题」同一原则。 |
> | **E4** | `d1b22a5` | `Usage::input` 文档改为「billed at the full rate」+ 明确写出 **cache-exclusive**、「整段 prompt = `input + cache_read + cache_write`」、并说明「OpenAI 的 `prompt_tokens` 含缓存命中，**在入口处减掉**」。**正是方案 (a)，且把语义写进了文档**——问题的根源就是文档有歧义。 |
> | **E5** | `efe3758` | `ARCHITECTURE.md` 已无 `230` 与任何测试数——**删掉数字而非更新它**，正是建议的做法（硬编码的计数注定再漂移）。 |
> | **E6** | `9b7fb16` | §2.4 不变量 4 **与** D15 两处都改：类别**正交而非有序**、安全来自**要求每个来源显式分类**、`exec` 默认是**兜底提醒而非保证**（**会被 `--allow exec` 放行**）。提交说明里也写明了「读者若以为默认已最安全，可能删掉显式 `permission()` 把 A1 放回来」——**抓住了要害**。 |
> | **E7** | `9b7fb16` | 选了**选项 (a)**（收窄声明），措辞已改为「本规范 §2.4 对**内置工具**的可执行部分」，并指向真实执行点：**5 个来源各自在模块测试中断言 `permission()`**（已核实，5/5 都有）。 |
> | **D5** | `0f6c562` | 相对 `path` 改为对**声明它的配置文件所在目录**解析。**用 `has_root()` 而非 `is_absolute()`**——因为 Windows 上 `/opt/team` 有 root 但不是 "absolute"；`command` 不动（它可以是 `PATH` 上的程序）。**这个平台细节评审方没想到，执行方想到了。** |
>
> **🏆 E7：执行方有理有据地否定了评审方的推荐，而且它是对的。** 评审方推荐选项 (b)
> （把 conformance 检查扩到来源工具），执行方选 (a) 并给出理由：
> **审批/命名检查是「基于名字」的，不适用于服务端自报的工具**——`web`/`mcp-http`/`mcp-stdio`
> 的工具名来自远端，规则 5 的 `snake_case` **不能强加**给它们；能平移的其实只有
> `permission()` 类别，而那已被模块测试覆盖。**评审方接受这个论证并承认 (b) 部分有误**——
> 这比机械照做更有价值。
>
> **护栏复核**：无新增依赖声明、无 `#[allow]`、无业务代码平台 `#[cfg]`、无 `unsafe`/`TODO`、
> 无无关重构。已提交状态实测 **289 通过 / 0 失败**。

**评审方对 E 组的排序**（**全部已完成**）：**E7 → E1 → E6 → E3 → E2 → E4 → E5**。
E1、E6、E7 同属「审批/隔离模型」这条线，**建议一起做**：E1 管具体逃逸，E6 管文档依据，
E7 管为什么当初没被发现。E5 可以在任何一次顺手的提交里带上。

---

## 8.5 F 组 · 六维质量审核发现（2026-11-26）

> **来源**：项目负责人要求按**语法与类型正确性 / 功能正确性 / 确定性验证 / 架构合理性 /
> 性能效率 / 可维护性**六个维度审核项目质量。逐维度实测后，**只有功能正确性与性能效率
> 两个维度发现了待办项**，其余四个维度未发现缺陷（依据见
> [REVIEW.md §11](REVIEW.md)）。

### F1 · 🆕 核心循环的四个公开行为**零测试覆盖**（**建议优先**）

- **状态**：已完成 (0a4ed7b) · **成本**：约 1 天 · **影响**：**中高**（公开 API + 文档化行为 + 无任何验证）
- **问题（2026-11-26 评审方实测计数）**：`Agent` 的文档注释写明了这些行为，源码里有实现，
  **但整个测试套件里一次都没出现**：

  | 公开 API | 源码出现 | **测试文件出现** |
  | --- | --- | --- |
  | `Agent::steer()`（运行中注入消息） | 2 | **0** |
  | `Agent::follow_up()`（agent 本将停止时排队后续工作） | 8 | **0** |
  | `Agent::abort()`（取消当前 run） | 14 | **0** |
  | `CancelToken`（取消传播） | 28 | **0** |

  另有 `is_sequential`：**只在「声明层」被断言**（`tool_conformance` 检查
  `write_file`/`edit_file`/`bash` 返回 `true`），**从未验证循环是否真的把它们串行化**。
  而 `Agent` 的文档明确承诺「tool calls are preflighted sequentially, then executed in
  parallel **unless a tool declares itself sequential**」——**后半句没有任何测试**。
- **为什么这是缺陷**：`Agent` 在 STABILITY 的 Semver 表里，这些是**公开 API**；
  行为写在**文档注释**里，正是本项目反复出问题的那一类「文档承诺」。**若 `abort()` 或
  `steer()` 哪天静默失效，现有 289 个测试一个都不会红。**
- **⚠️ 纠正一个此前的判断**：E3/D9 里记录过「`abort` 无法 E2E 测试，因为跨平台发 SIGINT
  需要新依赖（护栏禁止）」——**那个结论只适用于 CLI/SIGINT 层**。
  **在库层完全可测**：用 `faux` provider，从另一个 task 调用 `agent.abort()`
  或触发 `CancelToken`，断言 `prompt()` 以「非错误」方式提前结束。
  **不需要任何新依赖。** 此前把两层混为一谈，导致这条被合理化了。
- **方案**：在 `crates/rsagent-agent/tests/agent_loop.rs` 加四个测试（全部用现有
  `harness()` + `faux`，无新依赖）：
  1. `steering_injects_a_message_mid_run` —— 让 faux 先回一个工具调用，运行中 `steer()`
     一条消息，断言它出现在下一轮的请求上下文里。
  2. `follow_up_keeps_the_run_going` —— 让 agent 本将停止时 `follow_up()`，断言它多跑了
     一个回合。
  3. `aborting_a_run_ends_it_without_an_error` —— 运行中调用 `abort()`，断言
     `prompt()` 返回 `Ok(())`（与 `agent.rs:422` 的 `Aborted` 分支一致）且不再有工具执行。
  4. `a_sequential_tool_is_not_run_in_parallel_with_others` —— 两个工具调用，其中一个声明
     `is_sequential`，断言它们的执行**不重叠**（用 faux 记录进入/离开顺序即可）。
- **验收**：上述四个测试存在且能捕获对应回归——**建议像 D1 那样带一个负向对照**
  （例如把 `abort()` 调用去掉，测试必须红）。
- **关联**：`docs/REVIEW.md` §11（功能正确性维度）、E3、D9、A1（同属「文档承诺无验证」）。

```
- 状态：已完成 (0a4ed7b)
- 验收证据（四个测试全部 A/B 验证，去掉被测行为即变红）：
  - steering_injects_a_message_mid_run
    A/B：注释掉 run_turns 的 inject_steering() → FAILED（user_texts 只剩 ["start"]）
  - follow_up_keeps_the_run_going
    A/B：inject_follow_up() 前加 `false &&` → FAILED（只跑了 1 轮）
  - aborting_a_run_ends_it_without_an_error
    A/B：去掉 token.cancel() → FAILED（「the aborted turn must not produce a completed
    assistant message」；未取消时 200 字 × 20ms 的流会跑完）
  - a_sequential_tool_is_not_run_in_parallel_with_others
    A/B：run_tool_calls 的 sequential 计算前加 `false &&` → FAILED（peak = 2）
- 关于 steer 的「运行中」措辞：`steer` 取 `&mut self`，且**不像 abort 那样有可克隆的句柄**
  （`abort` 经 `cancel_token()` 可从另一个 task 调用，steer 没有对应物），因此**公开 API
  下无法在 run 进行中 steer**。测试据此改为：在 run 前入队、断言它作为 user 消息被注入且
  与 prompt 不同（去掉 inject_steering 即红）。abort 测试则**确实**从另一个 task 取消（用
  token），且等到该回合真正开始流式后才取消，故确定（连跑 5 次全绿）。
- 无新依赖：用现有 harness + faux；自建 ProbeTool（is_sequential 探针）与 ConcurrencyProbe
  （峰值并发计数）。
- 门禁：fmt ✅ · clippy 0 警告 · agent_loop 31 → 35 · doc 0 告警。
```

### F2 · 🆕 每回合两次**同步阻塞**读记忆文件（低影响，顺手可修）

- **状态**：已完成 (fe411cf) · **成本**：约 0.5 天 · **影响**：低（内存占用与一致性，非正确性）
- **问题（2026-11-26 评审方实测）**：
  - `memory.rs:143` 用的是 **`std::fs::read_to_string`（同步阻塞）**，而项目其他文件操作
    一律用 `tokio::fs`——**与自身约定不一致**。
  - `system_prompt_with_memory()` 在**每回合被调用两次**：`agent.rs:750`（压缩路径）与
    `agent.rs:859`（构建请求）。**同一回合内把同一个文件读了两遍**，第二次读的是第一次
    刚读过、且期间不可能变化的内容。
  - 最坏情况：记忆上限 200 条 × 单条 2000 字符 = 约 400 KB，**每回合阻塞读 800 KB**。
    典型情况远小于此，实际影响低。
- **方案（二选一）**：
  - **(a) 每回合只读一次**（推荐，最小改法）：在 `compact_context` 里取一次渲染结果并传给
    `build_context`，消除重复读。
  - **(b) 改异步**：`render`/`recent` 改 `tokio::fs`，但这会让两个函数变 async，波及调用链
    ——**成本高于收益**，除非 (a) 之后仍有阻塞顾虑。
- **评审方倾向 (a)**：它同时解决「重复读」与「阻塞」两点（每回合从 2 次降到 1 次），
  且不改任何函数签名。
- **验收**：新增测试或断言：一个回合内记忆文件**只被读取一次**（可用一个计数型的
  `Memory` 替身，或断言 `render` 的调用次数）。
- **关联**：`docs/REVIEW.md` §11（性能效率维度）。**注意**：本条**不影响正确性**，
  E4 那次核实已确认压缩器不读 `Usage`，上下文预算计算是准确的。

```
- 状态：已完成 (fe411cf)，采用方案 (a)
- 实现：在 run_turns 里 `system_prompt_with_memory()` **每回合只调一次**（紧接
  inject_steering 之后、compact_context 之前），把渲染结果 `&str` 传入
  `compact_context`（测预算用）与 `stream_turn` → `build_context`（发请求用）。
  两个函数签名各加一个 `&str` 参数（**私有方法**，公开签名不变）。
- 副作用（已写入文档与 CHANGELOG）：本回合压缩蒸馏出的笔记，现在对**下一回合**的请求可见，
  而不再「回填」到本回合那条已经构建好的 prompt。这同时修好一个更细的一致性问题——
  此前**被测量的 prompt 与真正发出的 prompt 相差一条笔记**；现在二者是同一条字符串。
- 验收测试：a_turn_reads_memory_once（RecordingFaux 记录每个请求的 system prompt；
  窗口 40、5 条 300 字种子、turn 1 触发压缩蒸馏）
  - 断言「turn 1 的请求 prompt 含 seeded note」→ 记忆确实被折入
  - 断言「turn 1 的请求 prompt **不含** [compacted]」→ 渲染发生在蒸馏之前 = 本回合只读一次
  - 断言「turn 2 的请求 prompt 含 [compacted]」→ 下一回合重新渲染、看得到新笔记
  - A/B：把 build_context 改回自己再渲染一次（旧的两次读）→ FAILED
    （turn 1 的 prompt 立刻含 [compacted]）
- 门禁：fmt ✅ · clippy 0 警告 · 全量 292 → 297（F1 四条 + F2 一条）· doc 0 告警。
- 文档同步：agent.rs 的 system_prompt_with_memory / compact_context 文档注释、
  CHANGELOG.md（Fixed）。
```

---

> **评审方核实（2026-11-26 14:00，已提交状态 `fe411cf`）——✅ C1 / C2 / F1 / F2 四项全部通过**
>
> | 项 | 提交 | 核实要点 |
> | --- | --- | --- |
> | **C1** | `d632905` | 新增 `SourceHealth::NotChecked` 变体（**类型级区分**，优于字符串），文档写明「刻意**不是** `Unhealthy`：没有已知问题」。`report()`（`tools.rs:253`）把 `NotChecked` 计为**健康**（不计为问题，避免只读命令恒红）✓。**并额外做对一件评审方没要求的事**：对未启动的来源**省略工具数**，注释写明「工具数是**未知**而非 0——打印『0 个工具』会误导」。模式用 **`SourceMode::{Assemble, DeclaredOnly}` enum**（`main.rs:815`），**不是 bool** ✓，符合 lint 与 AGENTS.md。 |
> | **C2** | `9ca215a` | `DISTILL_QUIET_TURNS = 5` + `last_distill_turn` 计数 + `distill()` 在窗口内跳过写入。**只加频率门**，未动 `distill_messages` 与 `Memory` 存储约定（D16）✓。 |
> | **F1** | `0a4ed7b` | 四个测试名与建议**逐一对应**：`steering_injects_a_message_mid_run`、`follow_up_keeps_the_run_going`、`aborting_a_run_ends_it_without_an_error`、`a_sequential_tool_is_not_run_in_parallel_with_others`。**全部用现有 `harness()` + `faux`，无新依赖**——证实了「abort 在库层可测」的判断。 |
> | **F2** | `fe411cf` | `system_prompt_with_memory()` 改为**每回合调一次**，再以 `&str` 传给 `compact_context` 与 `stream_turn`/`build_context`——**正是建议的方案 (a)**，同时消除重复读与阻塞面，且未改任何公开签名 ✓。 |
>
> **C1 的额外亮点值得记录**：评审方只要求「未启动的来源报『未检查』且不计为问题」，
> 执行方**进一步发现「报 0 个工具」本身也是误导**——因为工具数是未知而非零。
> **这与本项目一贯在追的那类缺陷同源**（输出与事实不符），而且是执行方主动识别的新一例。
>
> 已提交状态实测 **297 通过 / 0 失败**。

---

## 8.6 G 组 · 新增规范的自查发现（2026-11-26）

> **来源**：执行方在 `aeb5d8b` 把四条「架构规则」写进 `AGENTS.md`。**新增的规范本身就是
> 一批「文档承诺」**，因此评审方按同一方法逐条回读代码核实。**四条里三条成立，一条的措辞
> 与代码不符。**

### G1 · 🆕 `AGENTS.md` 规则 2 的「only」与代码不符

- **状态**：已完成 (bb94eb4) · **成本**：约 10 分钟（改措辞） · **影响**：低中（可能诱导错误重构）
- **规则原文**（`AGENTS.md` 架构规则 2）：

  > **Avoid unnecessary `Arc`.** … In this tree `Arc` appears **only** where sharing is real:
  > the cancel flag (`cancel.rs`), the per-source circuit breaker, and the optional memory store.

- **实测（2026-11-26 评审方扫全树 `Arc<`）**：该断言里的「**only**」不成立。
  除它列举的三项外，`Arc` 还出现在**至少四处**，而且**每一处都是真实共享**（规则的原则
  没错，是**枚举不全**）：

  | 位置 | 用途 | 是否真实共享 |
  | --- | --- | --- |
  | `rsagent-ai/src/provider.rs:133,155` | `Arc<HashMap<String, Arc<dyn Provider>>>`——模型注册表共享 provider | ✅ 是 |
  | `sources/subprocess.rs:148` | `Arc<StdMutex<OutputBuffer>>`——两个排空任务与父级共享缓冲 | ✅ 是（**且必需**：`drain_into` 被 spawn 两次） |
  | `agent.rs` | `HealthProbe = Arc<dyn Fn()…>`——共享健康探针闭包（D13） | ✅ 是 |
  | `faux.rs` | 共享脚本化响应（测试替身） | ✅ 是 |
- **为什么值得修（而非只是措辞）**：规则用了「**only**」并给出封闭清单，读者会据此认为
  **清单之外出现 `Arc` 就是违规**。最可能被误伤的是 `subprocess.rs` 的
  `Arc<StdMutex<OutputBuffer>>`——它看起来像「用 Arc 取悦借用检查器」，实际是
  **两个 spawn 出来的排空任务与父级必须共享同一个缓冲**，去掉它无法编译或会丢失已读字节。
  **一条把合法用法列为违规的规范，会诱发一次错误重构。**
- **方案（二选一，推荐前者）**：
  - **(a) 去掉封闭性**：把「appears **only** where sharing is real: [三项]」改为
    「appears **where sharing is real** — the cancel flag, the per-source circuit breaker,
    the optional memory store, the provider registry, the subprocess drain buffer, …」
    即**列举改为示例**，并补上缺的四处（至少补 `subprocess.rs` 与 `provider.rs`）。
  - **(b) 保留封闭清单**：那就必须**先真的把其余 `Arc` 去掉**——但 `subprocess.rs` 那处
    **不能去**，故 (b) 不可行。
- **验收**：`AGENTS.md` 规则 2 不再声称 `Arc` 只出现在三处；文中列举的每一处都能在代码里找到。
- **关联**：A1 / A5 / D7 / D8 / D9 / E5 / E6 / E7 —— **同一类缺陷：文档承诺与代码不符。**
  这是本项目里第一例**由新增规范自己引入**的此类问题。

```
- 状态：已完成 (bb94eb4)，采用方案 (a)
- 改动：AGENTS.md 规则 2 去掉封闭的「only … : [三项]」，改为「Where Arc does appear, the
  sharing is real — for example …」，清单从三项扩为五项（补 provider registry 与
  subprocess drain buffer），并以 "for example" 明确列举非穷尽。
- 验收（逐处回读代码，全部命中）：
  - cancel flag        → cancel.rs:13,14（flag/notify）
  - circuit breaker    → sources/{local,mcp_http,mcp_stdio,skill,web}.rs 的 breaker 字段
  - optional memory    → agent.rs:98、tool.rs:38（Option<Arc<Memory>>）
  - provider registry  → provider.rs:133,155（Arc<HashMap<String, Arc<dyn Provider>>>）
  - subprocess drain   → sources/subprocess.rs:148（Arc<StdMutex<OutputBuffer>>，drain_into
    被 spawn 两次，与父级共享）
- 实测：全树 Arc< 扫描（非测试）共 30+ 处，全部为真实共享；「only + 三项」确为枚举不全。
- 门禁：改动仅 AGENTS.md（.md），fmt ✅ · clippy 0 警告 · 全量 297 通过 / 0 失败 · doc 0 告警。
```

### 另外三条规则的核实结论（✅ 全部成立，无需改动）

| 规则 | 核实方式 | 结论 |
| --- | --- | --- |
| **1 · Prefer newtypes** | 检查它引用的 `struct SessionId(String)` / `struct ToolName(String)` 是否存在 | ✅ **不构成缺陷**：原文写的是「**the shape being** …」，是**示意写法**而非引用现有类型。（两者确实不存在，但措辞已表明是形式示例。） |
| **3 · Prefer channels over shared state** | 核对它引用的两处 | ✅ 成立：事件流是 `AgentEvent` 经 unbounded `mpsc`；CLI 输入是 `input.rs` 的句柄。 |
| **4 · traits/enum，热循环免分配** | 核对它的**全部具体引用** | ✅ **全部存在**：`SourceMode::{Assemble, DeclaredOnly}`（`main.rs:815`，C1 刚加的）、`Permission`、`StopReason`、`Agent::run_turns`、四个 trait（`Tool`/`Provider`/`Approver`/`ToolSource`）。该条是**祈使句**（"avoid needless"），不是对现状的断言，故无可证伪之处。 |

### G2 · 🆕 规则 2 的**普适断言**仍有一处例外：`HealthProbe`

- **状态**：已完成 (4912b27)，采用方案 (a)（**只改措辞、未改代码**） · **成本**：约 10 分钟 · **影响**：低
- **背景**：G1 把「`Arc` 只出现在三处」改成了「Where `Arc` does appear, **the sharing is real**」。
  封闭清单的问题解决了，但**后半句从「枚举不全」升级成了一个全称命题**——
  它断言**全树的每一个 `Arc` 都对应真实共享**。
- **实测（评审方扫全树 `Arc<`，非测试共 33 处）**：**32 处成立，1 处不成立。**
- **唯一的例外**：`crates/rsagent-agent/src/agent.rs:30`

  ```rust
  pub type HealthProbe = Arc<dyn Fn() -> Vec<UnhealthySource> + Send + Sync>;
  ```

  它被 `clone()` 的**唯一地点**是 `agent.rs:853`：

  ```rust
  fn probe_health(&mut self) {
      let Some(probe) = self.health_probe.clone() else { return; };
  ```

  这次 clone **既不跨线程、也不跨生命周期**——它只是为了**在改动 `self.reported_unhealthy`
  并调用 `self.emit(..)` 之前，解开对 `self.health_probe` 的不可变借用**。
  这正是规则 2 自己第一句话所反对的情形
  （"Reach for shared ownership only when ownership genuinely crosses a thread or a lifetime"）。

- **佐证（说明这不是吹毛求疵）**：
  - `Agent` **没有 `derive`**（`agent.rs:85`；字段含 `Vec<Box<dyn Tool>>`，本就不可 `Clone`），
    所以这个 `Arc` 不是为了克隆 `Agent`。
  - 项目对**单所有权 trait object** 的一贯写法就是 `Box`：`agent.rs:90` 的
    `tools: Vec<Box<dyn Tool>>`、`agent.rs:94` 的 `approver: Option<Box<dyn Approver>>`。
    **`HealthProbe` 是全树唯一一处用 `Arc` 包单个 `dyn Fn` 的地方。**
  - `probe_health` 完全可以不 clone：`let Some(probe) = self.health_probe.as_ref() else …`
    之后 `let unhealthy = probe();`（返回**拥有所有权**的 `Vec`，借用到此结束），
    再遍历 `unhealthy` 去改 `self`。`Box<dyn Fn() + Send + Sync>` 同样满足 `Agent: Send`。
- **⚠️ 但评审方不建议改代码**：`HealthProbe` 是**公开 API**，`STABILITY.md:46` 明确把它列为
  **Semver**。把 `Arc` 改成 `Box` 是**破坏性变更**，而收益仅是「少一次原子引用计数增减」。
  **为一句文档措辞去付一次 major 版本，不划算。**
- **推荐（二选一，推荐前者）**：
  - **(a) 删掉那句全称断言，只留例子**——把「Where `Arc` does appear, **the sharing is real** —
    for example X, Y, Z」改成「`Arc` is used for the cancel flag (`cancel.rs`), the per-source
    circuit breaker, the optional memory store, the provider registry (`provider.rs`), and the
    subprocess drain buffer (`sources/subprocess.rs`).」
    **没有断言，就没有可被证伪的东西。**
  - **(b) 保留断言但收窄**：改成「**These** are the places `Arc` earns its keep — …」，
    把它从「全树普适」降为「以下这些」。
- **关联——这条的通用教训比 G2 本身值钱**：
  **不要把「全树现状」写进文档。** 本项目已因此栽了三次：
  - **E5**：`ARCHITECTURE.md` 写死「230 tests」（实际 267）→ 已改为**删掉数字**。
  - **G1**：`AGENTS.md` 写死「`Arc` 只在这三处」→ 已改为「for example」。
  - **G2**：`AGENTS.md` 的「the sharing is real」→ 同一个毛病的残留。

  **规律：文档应陈述「规则」（不随时间变），而不是「清单 / 计数 / 全称断言」（必然腐烂）。**
  写「用 `Arc` 要有真实共享的理由」是规则；写「`Arc` 只出现在这三处」是快照。
  **前者永远不会错，后者一定会错。**
- **验收**：`AGENTS.md` 规则 2 里不再有对**全树现状**的全称断言；五个例子仍逐处可查。

```
- 状态：已完成 (4912b27)，采用方案 (a)——只改措辞，未改代码
- 改动：AGENTS.md 规则 2 删掉全称断言「Where Arc does appear, the sharing is real」，
  改为纯列举「`Arc` is used for the cancel flag (cancel.rs), the per-source circuit breaker,
  the optional memory store, the provider registry (provider.rs), and the subprocess drain
  buffer (sources/subprocess.rs, shared by two spawned tasks and the parent).」
  —— 没有断言，就没有可被证伪的东西；五个例子逐处仍可查。
- 未改代码（评审方建议，已采纳）：HealthProbe 是 Semver 公开 API（STABILITY.md:46），
  Arc→Box 属破坏性变更，收益仅「少一次原子引用计数增减」，不值得付一次 major。
- 门禁：改动仅 AGENTS.md（.md），fmt ✅ · clippy 0 警告 · 全量 297 通过 / 0 失败 · doc 0 告警。
```

**✅ 评审方核实（2026-11-27）**：`git diff bb94eb4..4912b27 -- AGENTS.md` 确认全称断言
「Where `Arc` does appear, **the sharing is real** — for example …」**被整句删除**，改为
「**`Arc` is used for** the cancel flag (`cancel.rs`), the per-source circuit breaker, the
optional memory store, the provider registry (`provider.rs`), and the subprocess drain buffer
(`sources/subprocess.rs`, shared by two spawned tasks and the parent)」——**只留例子，
没有任何关于「全树现状」的断言**。同一 `git diff` 显示本轮**只动 `AGENTS.md`**，
`agent.rs:30` 的 `HealthProbe` 原样保留 `Arc`——**「只改措辞、不改代码」的建议被完整采纳**
（它是 Semver 公开 API，`STABILITY.md:46`，改成 `Box` 属破坏性变更，收益仅一次原子引用计数）。

> **这次修复的形态本身就是答案**：G1 的毛病是**封闭清单**（「只在这三处」），
> G1 的修法引入了**全称断言**（「每个 `Arc` 的共享都是真的」），而 G2 的修法
> **既不是清单也不是断言，只是「`Arc` 用在这些地方」**——**陈述用法，不做保证**。
> 陈述用法不会腐烂；清单和断言都会。

---

## 8.7 H 组 · 队列收尾（2026-11-27）

> **来源**：§10 路线图在 G1/G2 之后列出的**最后一项测试缺口**——
> 「`--cwd` 与 `--verbose` 的 E2E 覆盖」（见 REVIEW.md §7「仍欠」、§10 路线图）。

### H1 · `--cwd` 与 `--verbose` 的 E2E 覆盖

- **状态**：已完成 (91b8580) · **成本**：约 0.5 天 · **影响**：中（两个用户可见的顶层 flag 此前零 E2E）
- **问题**：`--cwd`（工作目录，决定读哪个 `AGENTS.md`/`rsagent.toml`、会话与熔断器基准）
  与 `--verbose`（stderr 诊断摘要）是**顶层 CLI flag**，却**没有任何端到端测试**——
  D1/D2 关闭审批与退出码的 E2E 缺口后，这是 REVIEW.md §7 记录的唯一剩余缺口。
- **方案**：在 `crates/rsagent/tests/cli.rs` 加两个测试（用现有 `rsagent()` + `temp_dir()`，
  无新依赖）：
  1. `cwd_flag_selects_which_agents_md_is_read` —— `AGENTS.md` 哨兵放在 `<dir>`，
     进程从**空的默认 cwd** 启动并传 `--cwd <dir>`；断言保存的会话 system prompt 含哨兵。
  2. `verbose_adds_a_summary_to_stderr_without_touching_stdout` —— 正面：stdout 恒为
     `(faux) you said: hi\n` 且 stderr 含 `[verbose]`；负面（反向对照）：不加 `--verbose`
     时 stderr **不含** `[verbose]`。
- **验收**：两个测试存在且能捕获对应回归——**各带 A/B**（见下）。
- **关联**：REVIEW.md §7「仍欠」、§10 路线图；与 D1/D2 同属「用户可见契约的 E2E 覆盖」。

```
- 状态：已完成 (91b8580)
- 验收证据（两个测试均 A/B 验证，去掉被测行为即变红）：
  - cwd_flag_selects_which_agents_md_is_read
    A/B：从测试里去掉 `--cwd <dir>`（改用空的进程 cwd）→ FAILED
    （会话 system prompt 不含 CWD-SENTINEL-INSTRUCTIONS）
  - verbose_adds_a_summary_to_stderr_without_touching_stdout
    A/B：从正面运行里去掉 `--verbose` → FAILED（stderr 无 [verbose]）
    负面控件：不加 --verbose 时 stderr 确不含 [verbose]（反向对照）
- 无新依赖：复用现有 rsagent()/temp_dir() 与 `--faux` 离线 provider。
- 门禁：fmt ✅ · clippy 0 警告 · 全量 297 → 299（+2）· doc 0 告警。
```

**✅ 评审方核实（2026-11-27）**：两个测试逐行回读通过。**评审方不能改 `crates/`，故无法
亲自复跑执行方声称的 A/B**，改为独立验证「**测试本身不可能空转通过**」：

- `cwd_flag_selects_which_agents_md_is_read` —— 哨兵只写在 `<dir>/AGENTS.md`，而进程从
  `default_cwd()` 启动；后者是 `cli.rs:13-20` 用 `OnceLock` 建的**空临时目录**
  （`temp_dir()/rsagent-cli-cwd-<pid>`），其中没有 `AGENTS.md`。**哨兵只可能来自 `--cwd`。**
  该测试另写自己的 `temp_dir("cwd-agents-md")`，**不污染**共享的 `default_cwd()`。
- `verbose_adds_a_summary_to_stderr_without_touching_stdout` —— **自带阴性控件**（不加
  `--verbose` 时 stderr 不含 `[verbose]`），且正面断言 stdout **恰好等于**
  `"(faux) you said: hi\n"`（是「等于」，不是「包含」）。`[verbose]` 标记为真
  （`main.rs:503`、`main.rs:914`、`render.rs:257/265/278`）。

**评审方复跑四道门禁 @ `91b8580`：299 / 299 通过，0 失败——与自报一致。**

---

## 8.8 I 组 · 空闲核查发现（2026-11-27）

### I1 · `docs/tool-call-journey.html` 两处与代码不符（低优先级，但属「文档承诺 vs 实际」）

- **状态**：已完成 (e0406bf)，采用方案「只改文档、不改代码」 · **成本**：约 10 分钟 · **影响**：低

**背景**：评审方在空闲轮次沿「文档承诺 vs 实际」核查两个 HTML 图解页。
`approval-and-fence.html` 的 24 格安全语义矩阵已于上一轮核实（**全对**，见 §9）。
本轮核 `tool-call-journey.html`：**11 步里的 9 步**，以及 `3/4` 上下文预算、
`32_000` 截断上限、「审批先于 start」、`is_sequential` 整批串行、`needs_prompt` 才发请求、
7 个源码文件路径、示例名 `end_to_end`——**全部与代码一致**。但发现两处不符：

**（1）第 6 步的警告框把错误语义说反了（material）**

页面 `docs/tool-call-journey.html:422-424` 原文：

> 模型级失败（缺密钥、网络）**不是** `Result::Err`：它被记进 `last_error`，返回的仍是 `Ok(())`。
> CLI 的 `--print` 会检查 `error_message()` 来决定退出码。

**实测：两句都不成立。**

- `crates/rsagent-agent/src/agent.rs:454-462`：`StopReason::Error` 分支**明确返回 `Err`**——
  `return Err(AgentError::ModelFailed { message });`。紧邻的源码注释（`agent.rs:444-445`）
  写的是**相反**的话：「a model error is a failure the caller must see,
  **so it is returned rather than swallowed**」。
- `crates/rsagent/src/main.rs` **从不调用 `Agent::error_message()`**（对 `crates/rsagent/src`
  全目录 grep：**0 命中**）。错误是从 `run_prompt`（`main.rs:1274` 的
  `outcome.map_err(anyhow::Error::from)`）以 `anyhow::Error` 冒泡到 `main` 的。
- 页面这句还**与项目自己的契约打架**：`README.md:589` 与 `docs/EXTENSIBILITY.md:451` 都写
  「模型级失败 → 退出码 `1`」——**只有走 `Err` 路径才可能得到 1**。
- `Agent::error_message()` 的真实消费者是**测试**（`tests/agent_loop.rs:186`、`:1279`），不是 CLI。

**正确表述**：`Aborted` 才是「不是 `Result::Err`」的那一个——`agent.rs:446-453` 记入
`last_error` 后 `return Ok(())`，这也正是 README 说「用户中断退 `0`」的原因。
**页面把 `Aborted` 的性质安到了 `Error` 头上。**

**（2）第 3 步的三件事顺序写反了（minor）**

页面 `:351-356` 写「每轮先做三件事：`probe_health()`；`inject_steering()`；`compact_context()`」。
`crates/rsagent-agent/src/agent.rs:411-420` 的真实顺序是
**`inject_steering()` → `compact_context()` → `probe_health()`**（`TurnStart` 在三者之后）。
三件事都会发生、`TurnStart` 仍在最后，故**可观察的事件顺序不受影响**；但列出的调用顺序是错的。
（另注：`inject_steering` 排在 `compact_context` **之前**是有意义的——反过来，
刚插队的消息可能立刻被裁掉。）

**建议（给执行方）**：

1. 把 `:422-424` 的警告框改成：模型级失败**会**返回 `Err(AgentError::ModelFailed)`，CLI 靠它退 `1`；
   **`Aborted` 才是**那个「记入 `last_error`、返回 `Ok(())`」的分支（README 的 exit `0` 说的就是它）。
2. 把 `:351-356` 三件事的顺序改为 `inject_steering()` → `compact_context()` → `probe_health()`。
3. **不要**为了这两句文档去改代码——代码与 README/STABILITY 一致，**是页面过期了**。

**这条发现的意义超出它本身**：评审方一直把「`docs/*.html` 两页不受任何门禁保护」列为
**唯一剩余的结构性观察**（非待办）。此前它是**理论风险**（「符号可能随重命名过期」），
**现在它已经真实发生了**——而且腐坏的不是标识符（那部分 2026-11-20 核过），
是**散文里的语义**。这正是「没有回归保护」的定义。

```
- 状态：已完成 (e0406bf)，只改 docs/tool-call-journey.html，未改代码
- 改动 1（第 6 步警告框，material）：改为「模型级失败会返回 Err(AgentError::ModelFailed)，
  CLI 靠它退 1；Aborted（用户中断）才是那个『记入 last_error、返回 Ok(())』的分支，
  所以 README 说中断退 0」。
  依据：agent.rs:454-462（Error → return Err(ModelFailed)）、agent.rs:446-453
  （Aborted → last_error = error_message; return Ok(())）；README.md 的退出码表
  （模型失败 1 / 中断 0）。
- 改动 2（第 3 步，minor）：三件事顺序改为 inject_steering() → compact_context() →
  probe_health()。依据：agent.rs:411-419。
- 改动 3（第 3 步 chips，执行方另发现，I1 未提）：把「发出」chips 由
  SourceUnhealthy → ContextCompacted 改为 ContextCompacted → SourceUnhealthy。
  依据：ContextCompacted 在 compact_context 内发射（agent.rs:808），SourceUnhealthy 在
  probe_health 内发射（agent.rs:860），而调用顺序是 compact_context 先于 probe_health
  ——故**可观察的事件顺序确会受影响**（I1 原文「顺序不受影响」此处不准确），chips 与
  正文必须一致。
- 未改代码：页面过期，代码与 README/STABILITY 一致（评审方建议 3，已采纳）。
- 验收：`cargo test -p rsagent --test docs` → ✅ 2 passed / 0 failed（HTML 本身无门禁，
  此项仅证明未破坏仓库 markdown/链接检查）。
```

**评审方核实（2026-11-27，`e0406bf`）**：三处改动逐句回读代码，**全部成立**。
- 改动 1 与 `agent.rs:454-462`（`Error` → `return Err(AgentError::ModelFailed { message })`）、
  `agent.rs:446-453`（`Aborted` → `self.last_error = error_message; … return Ok(())`）、
  README 退出码表（模型失败 1 / 中断 0）**逐条吻合**——**页面现在与 README/EXTENSIBILITY 不再打架**。
- 改动 2 与 `agent.rs:411-419` 的实际调用顺序吻合。
- 改动 3（**执行方自行发现，I1 未提**）**经我复核成立**：`ContextCompacted` 在 `agent.rs:808`
  （`compact_context` 内）发射，`SourceUnhealthy` 在 `agent.rs:860`（`probe_health` 内）发射，
  而 `compact_context`(`agent.rs:417`) **先于** `probe_health`(`agent.rs:418`)——**故可观察的
  事件顺序确会受影响**。另跑 `cargo test --locked -p rsagent --test docs` → ✅ **2 passed / 0 failed**。

> **⚠️ 评审方的更正（2026-11-27）**：我在 I1 里把第 3 步判为 **minor**，理由是「三件事都会发生、
> `TurnStart` 仍在最后，**可观察的事件顺序不受影响**」。**这个判断是错的**——`ContextCompacted`
> 与 `SourceUnhealthy` 的相对顺序**确实可观察**，页面把它们画反了，这不是措辞问题而是**事实错误**。
> **执行方在没有我提示的情况下发现并修正了它，还给出了两处发射点的行号作为依据。**
> 这修正了我对「什么算 minor」的尺度：**判断可观察性要看事件发射点，而不是看函数调用清单。**

**⚠️ 流程缺陷（第三次出现，与前两次同源）**：I1 的修复**只改 `docs/tool-call-journey.html`**——
它既不在**代码基线**（`crates/ .github/ deny.toml`）里，也不在**契约文档基线**
（`AGENTS.md README.md STABILITY.md CHANGELOG.md docs/EXTENSIBILITY.md docs/ARCHITECTURE.md`）里。
**两个基线同时纹丝不动。** 本轮之所以没漏，是因为评审方额外看了 `git log <上次评审提交>..HEAD`。
→ 已把 §5 的触发条件改为「**以上次评审提交为起点**」，两条基线只用于决定**复核范围**。

---

## 8.9 J 组 · CLI 界面覆盖普查（2026-11-27 空闲轮）

### J1 · 三个已文档化的 CLI flag **零行为覆盖**（低优先级 · 补回归保护）

- **状态**：已完成 (1be7fdd = J1a；695a73e = J1b；J1c 未做) · **成本**：约 30 分钟（只做 `--anthropic` 则约 15 分钟） · **影响**：低

**这条不是缺陷**——三个 flag 的实现评审方都逐条回读过，**当前行为全部正确**。
它是一条**回归保护缺口**：`--anthropic` 已由 J1a 覆盖（`1be7fdd`）；
**剩下 `--no-bash` / `--allow-outside-cwd` 两个，改坏其中任何一个，304 个测试仍会全绿**。

**背景**：此前多轮都在沿「文档承诺 vs 实际」挖。本轮换了个新角度——
**把 CLI 的真实界面与测试的实际引用逐一对照，找「已文档化但没人验过」的界面。**

**方法（关键是第二步）**：

1. 跑 `target\debug\rsagent.exe --help` 与 `tools --help`，取**真实**界面：**26 个顶层选项**
   （`-m/--model`、`-p/--print`、`--json`、`--log`、`-v/--verbose`、`--base-url`、`--api-key`、
   `--faux`、`--faux-tool`、`--anthropic`、`--cwd`、`--system`、`--max-turns`、`--temperature`、
   `--max-tokens`、`-y/--yes`、`--allow`、`--session`、`--continue`、`--memory`、`--no-color`、
   `--allow-outside-cwd`、`--tools`、`--no-bash`、`--list-tools`、`--thinking`）
   + `tools` 子命令 5 个（`list`/`doctor`/`add`/`remove`/`reset`）。
2. 统计每个 flag 在 `crates/` 下**所有** `tests\*.rs` 里的引用次数。
3. **逐条回读引用上下文**——因为**引用计数会骗人**。

**为什么引用计数会骗人**：`crates/rsagent/tests/cli.rs:99-126` 的 `help_lists_the_flags()`
把 14 个 flag 名放进数组，断言它们出现在 `--help` 输出里。**这类引用只证明「flag 存在」，
不证明「flag 有用」。** 引用计数为 1 的 flag，其唯一引用就是那个数组。

**结果——三个 flag 的行为零覆盖**（括号内为唯一引用位置）：

| flag | 唯一引用 | 行为实现 | 库层是否有测试 |
| --- | --- | --- | --- |
| **`--anthropic`** | `cli.rs:109` | `main.rs:615-663`（provider 选择 + 默认模型 + provider_id）、`main.rs:749-753`（缺 key 时报哪个环境变量） | provider **有**（`providers/anthropic.rs` 5 个测试）；**flag 的接线没有** |
| `--no-bash` | `cli.rs:114` | `main.rs:1045-1053`（`--tools` 覆盖 config 的 `only`；`--no-bash` 追加到 `exclude`） | **没有**（CLI 层也没有） |
| `--allow-outside-cwd` | `cli.rs:112` | `main.rs:696-699`（flag → `PathFence::Unrestricted`/`WorkingDirectory`） | **有**（`agent_loop.rs:810` 断言 `text.contains("outside the working directory")`、`:832` 用 `PathFence::Unrestricted`）——缺的只是那 4 行映射 |

**为什么 `--anthropic` 最值得补**：`README.md:121` **明确承诺** CLI 会
「prints the exact variable to set (`OPENAI_API_KEY` or `ANTHROPIC_API_KEY`)」。
该承诺的实现是 `main.rs:749-753`，而**它只有 OpenAI 那一半有测试**：
`cli.rs:342-387` 的 `a_print_run_without_an_api_key_exits_nonzero` 断言
`stderr.contains("OPENAI_API_KEY")`。**README 写了两个变量，测试只锁了一个。**
且它**完全可离线测试**：不需要网络、不需要 key、不需要新依赖。

**📋 可直接粘贴的工单（J1a · `--anthropic`，建议只做这一条）**

```rust
#[test]
fn the_anthropic_flag_names_its_own_env_var() {
    // README promises the message names the right variable for the chosen provider.
    // The OpenAI half is covered above; this is the other half.
    let dir = temp_dir("no-key-anthropic");
    let output = rsagent()
        .current_dir(&dir)
        .env_remove("ANTHROPIC_API_KEY")
        .env_remove("RSAGENT_API_KEY")
        .args(["--anthropic", "--print", "hi"])
        .output()
        .expect("run rsagent");

    assert_eq!(
        output.status.code(),
        Some(2),
        "a missing key is a usage error, so exit 2"
    );
    let stderr = String::from_utf8_lossy(&output.stderr);
    assert!(
        stderr.contains("missing API key"),
        "stderr should explain the failure: {stderr}"
    );
    assert!(
        stderr.contains("ANTHROPIC_API_KEY"),
        "stderr should name the env var for the chosen provider: {stderr}"
    );
    // The point of this test: it must name *this* provider's variable, not the other one.
    assert!(
        !stderr.contains("OPENAI_API_KEY"),
        "the message must not name the other provider's variable: {stderr}"
    );
}
```

- **最后那条负面断言才是这条测试真正的价值**——它锁的是「**选对**变量」，而不只是「打印了某个变量」。
- `env_remove` 与独立 temp cwd 是照抄现有测试的做法（`cli.rs:348-352` 注释：temp 工作目录
  防止附近的 `.env` 补上一个 key；`rsagent()` 助手已设 `current_dir(default_cwd())` +
  `env_remove("RSAGENT_USER_CONFIG")`）。
- **顺带覆盖**：`--anthropic` 的默认模型 `claude-3-5-sonnet-latest` 与 `provider_id = "anthropic"`
  也经由同一次运行被走到（`main.rs:615-616`、`:659-660`）。

**J1b · `--no-bash`（可选，约 10 分钟）**：仿照已有的
`cli.rs:863-886` 的 `the_tools_flag_overrides_the_config()`，用
`--list-tools --no-bash` 断言列表里**没有** `bash`（该测试用 `listed_tools(&stdout)` 助手）。

**J1c · `--allow-outside-cwd`（建议不做）**：库层两态都已有测试，缺的只是 4 行映射，
性价比最低。**如果时间有限，只做 J1a 即可。**

**顺带核实（非缺陷，已记入 §9）**：

- `--model` 在测试里 **0 引用**，但**这是合理的**：`--faux` 下 `main.rs:664-668` 把 model key
  固定为 `"faux-1"`（`--model` 被忽略），真实 provider 又要网络。实测
  `--faux --model bogus` 与 `--faux --model claude-sonnet-4-20250514` 都成功、exit 0。
- 评审方一度怀疑「未知 model id → 无 context window → 压缩静默失效」，**经查不成立**：
  **窗口由 provider 决定，不由 model id 决定**——`crates/rsagent-ai/src/types.rs:127-146` 的
  `Model::openai_compatible()` 无论 id 是什么都设 `context_window: 128_000`、
  `max_tokens: 16_384`；`crates/rsagent-ai/src/providers/anthropic.rs:41` 设 `200_000`；
  `faux.rs:94` 设 `128_000`。
- `.env` 的信任边界**与文档一致**，不构成缺陷：`main.rs:188-231` 的
  `const PROTECTED_ENV: &[&str] = &["RSAGENT_BASE_URL", "RSAGENT_USER_CONFIG"];` 会在
  `dotenvy` 之后移除**由 `.env` 新引入的**受保护变量并打印一行说明；
  **`RSAGENT_API_KEY` 故意不在名单**（`README.md:85-93` 就教用户把 key 放进 `.env`；
  `README.md:655-659` 的表格标出哪两个「Not read from `.env`」；
  `README.md:662-670` 有 Trust boundary 免责声明）。残留风险已被该免责声明覆盖，
  且封堵它会破坏文档推荐的主流程。

**⚠️ 评审工具自身的坑（本轮新发现，方法论）**：**`Get-Content` 在本环境会错误解码 UTF-8。**
对 `docs/ACTIONS.md`（200,152 字节、**2,715 行**）：`Get-Content` 报 **1,493 行**、
`-Raw` 长度 **138,993 字符**，`-Tail` 输出**乱码**；而
`[System.IO.File]::ReadAllText` 报 **120,661 字符 / 2,715 个 LF**（**正确**，
与 `read`/`grep` 工具的行号一致）。
**故行号一律以 `read` / `grep` 工具或 .NET API 为准，绝不用 `Get-Content` 计数或定位。**
这与既有的「不要用 shell 往返编辑 UTF-8 文件」是**同一类风险的两种表现**。

```
- 状态：已完成 (1be7fdd = J1a；695a73e = J1b；J1c 未做，理由见下)
- 验收证据（两条均 A/B 验证，去掉被测行为即变红）：
  - J1a · the_anthropic_flag_names_its_own_env_var
    A/B：把 main.rs 的 `if cli.anthropic { ANTHROPIC_API_KEY_ENV }` 临时改成恒取
    OPENAI_API_KEY_ENV → FAILED（stderr 只报 OPENAI_API_KEY）
    三条断言：exit 2 · stderr 含 "missing API key" 与 "ANTHROPIC_API_KEY" · stderr 不含
    "OPENAI_API_KEY"（最后一条才是价值所在——锁「选对变量」而非「打印了某变量」）
  - J1b · the_no_bash_flag_drops_bash_from_the_tool_list
    A/B：把 main.rs 的 `if cli.no_bash { exclude.push("bash") }` 临时禁用 → FAILED
    含**阴性控件**：不加 --no-bash 时列表里**有** bash——否则「列表恒空」也能骗过正向断言
- J1c（--allow-outside-cwd）未做：评审方标注「建议不做」（库层两态已有测试，缺的只是 4 行映射）。
  J1b 本轮补齐后，三个 flag 中**只剩 J1c 的 4 行映射无覆盖**。
- 无新依赖：复用现有 rsagent()/listed_tools()，完全离线。
- 门禁：fmt ✅ · clippy 0 警告 · 全量 304 → **305**（+1）· doc 0 告警。
```

### J2 · OpenAI 的 `build_request_body` **从不测试** `temperature` / `max_tokens`（低优先级 · 补回归保护 · **可立即做**）

- **状态**：已完成 (1be7fdd) · **成本**：约 10 分钟 · **影响**：低（**修复前**：删掉
  `openai.rs:282-286` 四行，299 个测试全绿；**现已由两条单测锁住**——再删会变红）

**两个兄弟 provider 不对称。** Anthropic 侧有测试：
`crates/rsagent-ai/src/providers/anthropic.rs:781-812` 的
`maps_thinking_levels_to_a_budget_below_max_tokens` 用 `body_for(level, max_tokens)` 断言
`body["temperature"] == 0.5`、thinking 开启时 `body.get("temperature").is_none()`、
budget 严格小于 `max_tokens`。

OpenAI 侧没有：`crates/rsagent-ai/src/providers/openai.rs:705-740` 的
`maps_thinking_levels_to_reasoning_effort` **只测 `thinking`**；而
`openai.rs:282-286` 写入 `temperature` / `max_tokens` 的那四行**没有任何断言**
（全文件 grep `temperature|max_tokens` 只有 5 处：`:282`、`:283`、`:285`、`:286` 的写入，
加 `:614` 的 fixture 字段）。

**后果（修复前的状态）**：删掉 `openai.rs:282-286` 这四行，**299 个测试全绿**。
**现已被 `1be7fdd` 的两条单测锁住**：`a_custom_temperature_and_max_tokens_reach_the_request_body`
与 `sampling_knobs_are_absent_unless_set`（后者锁「未设置时两个键都不存在」）。

**工单（约 10 分钟；纯函数单测，无新依赖、无库改动）**：

```rust
#[test]
fn a_custom_temperature_and_max_tokens_reach_the_request_body() {
    let model = test_model();
    let context = Context::default();
    let options = StreamOptions {
        temperature: Some(0.2),
        max_tokens: Some(512),
        ..StreamOptions::default()
    };
    let body = build_request_body(&model, &context, &options);
    assert_eq!(body["temperature"], json!(0.2));
    assert_eq!(body["max_tokens"], json!(512));
}

#[test]
fn sampling_knobs_are_absent_unless_set() {
    let body = build_request_body(&test_model(), &Context::default(), &StreamOptions::default());
    assert!(body.get("temperature").is_none());
    assert!(body.get("max_tokens").is_none());
}
```

**第二条的反向断言才是价值所在**——它锁住「**只在设置时才发**」，而不只是「发了」。

```
- 状态：已完成 (1be7fdd)
- 验收证据（A/B 验证）：
  - a_custom_temperature_and_max_tokens_reach_the_request_body
    A/B：临时把 openai.rs:282-286 的两个 `if let Some(...)` 写入块包进 `if false` → FAILED
  - sampling_knobs_are_absent_unless_set（反向断言，A/B 下仍正确通过——它锁「不发」）
- 一处与工单的偏差：工单写 `assert_eq!(body["temperature"], json!(0.2))`，但
  `StreamOptions.temperature` 是 `f32`，`json!(temperature)` 按 `f32 -> f64` 加宽，与 f64 字面量
  `0.2` 不相等（实际是 0.20000000298023224）。改为 `json!(0.2f32)`，与 body 走同一条加宽路径；
  用 `as f32` 回比会被 clippy 的 `as_conversions` 拦下（禁 `as`），故采用 `json!(0.2f32)`。
- 无新依赖：纯函数单测，复用现有 test_model()/Context/StreamOptions。
- 门禁：fmt ✅ · clippy 0 警告 · 全量 304 · doc 0 告警。
```

### J3 · `--thinking` + `--temperature` 在 OpenAI 侧**无护栏**，README 只写了 Anthropic 那一半（**文档缺口 · 建议只改文档**）

- **状态**：已完成 (e73670c，只改文档) · **成本**：约 5 分钟 · **影响**：低（文档缺口）

**代码事实（评审方逐行读过，可复现）**：

- `crates/rsagent/src/main.rs:687-693` 把 `cli.temperature`、`cli.max_tokens`、`cli.thinking`
  **一起**放进同一个 `StreamOptions`，**没有交叉校验**——全文件只有 `:105` 一处
  `requires = "faux"`，**没有任何 `conflicts_with`**。所以这个组合完全可达。
- `crates/rsagent-ai/src/providers/openai.rs:282-290` 把 `temperature` 与
  `reasoning_effort` **各自独立**写入 body——两者**可以同时出现**。
- Anthropic 侧**有**护栏：`crates/rsagent-ai/src/providers/anthropic.rs:315-324` 的注释明写
  「Extended thinking and a custom temperature are mutually exclusive on the Messages API:
  with thinking enabled, temperature must stay at its default」，代码在 thinking 开启时
  **丢掉 temperature**；`anthropic.rs:797` / `:803` / `:812` 三条断言锁住该行为。
- `README.md:705-709` 原文：「…while Anthropic gets an enabled `thinking` block with a
  `budget_tokens` derived from the level (capped below `max_tokens`). **With thinking enabled
  Anthropic requires the default temperature, so a `--temperature` is dropped in that case.**」
  ——**只交代了 Anthropic 这一半**。

**外部事实（⚠️ 评审方无法实测**：本机无 API key、评审轮次不联网调用真实端点；以下依据外部资料，
非本项目实测）：OpenAI 的 reasoning 模型（o1/o3/o4、GPT-5 系列）**拒绝非默认 temperature**，
返回 400 `unsupported_value`。多个独立来源一致：
[Braintrust 的说明](https://docs.braintrust.dev/kb/temperature-parameter-included-in-gpt-5.md)、
[repowise 的修复提交](https://github.com/repowise-dev/repowise/commit/489a7fd8a057e03159e6d4fb66f3c0d2c9c1e8e1#1)、
[notte 的 PR](https://github.com/nottelabs/notte/pull/1446#1)。Braintrust 那条还给出边界：
**GPT-5.1 及以后只在 `reasoning_effort = none` 时接受 temperature**。

**所以**：`--thinking low --temperature 0.2` 对 OpenAI reasoning 模型 → 400；
**同一条命令对 Anthropic 正常**。

**为什么建议只改文档、不改代码**（三条理由都指向本项目自己已经栽过的坑）：

1. **按 model id 前缀建表会腐烂**——那正是 E5（写死「230 tests」）、G1（「只在这三处」）、
   G2（全称断言）三次栽的同一个坑，而模型家族列表比这三者烂得**更快**。
2. **无条件在 thinking 开启时丢掉 temperature 是错的**——本项目支持任意 `--base-url` 的
   OpenAI 兼容端点（vLLM / Ollama / 各类网关），它们**同时接受**两者；无条件丢弃等于
   **静默忽略用户显式给的 flag**，比一个 400 更糟——用户不会知道自己被忽略了。
3. `Model.reasoning` 这个现成的能力位**目前 CLI 从不设为 true**（见 J4），
   所以按它做护栏**今天根本不会触发**，等于没修。

**建议**：在 `README.md:705-709` 那段补一句，把 OpenAI 侧说清楚，例如
「On OpenAI reasoning models (o-series, GPT-5+) a non-default `temperature` is rejected while
reasoning is active, so `--temperature` is sent as-is — pass it only with models that accept it.」
**一句话，零风险**，与 README 既有的 Trust boundary 风格一致。

这条同时是「**文档承诺 vs 实际**」类：README 那段把两个协议**并列对照**，
却只交代了其中一个对这个交互的处理，读者很容易以为两边都管了。

```
- 状态：已完成 (e73670c)
- 改动：README.md 的 `--thinking` 段落补上 OpenAI 那一半——reasoning 模型（o-series、GPT-5+）
  在推理开启时拒绝非默认 temperature，故 `--temperature` 原样发出，请只对接受它的模型使用。
- 未改代码（采纳评审方的三条理由）：①按 model id 前缀建表会腐烂（E5/G1/G2 的同一个坑）；
  ②无条件丢弃 temperature 会静默忽略用户显式给的 flag，比 400 更糟（本项目支持任意
  --base-url 的兼容端点）；③`Model.reasoning` 今天从不被 CLI 设为 true（见 J4），按它做护栏
  根本不会触发。
- 无新依赖；纯文档，门禁四道照跑（全量 304）。
```

### J4 · `Model.reasoning` 是**只写不读**的公开字段（低优先级 · 一致性）

- **状态**：已完成 (e73670c，只改文档注释) · **成本**：约 5 分钟 · **影响**：低

- 定义：`crates/rsagent-ai/src/types.rs:120-122`，文档注释「Whether the model exposes a
  reasoning/thinking channel」，`#[serde(default)]`，配套 `with_reasoning()`（`:149-154`）与
  `without_reasoning()`（`:156-161`）。
- **全树 grep `\.reasoning|reasoning:` 只有 9 处，全是赋值，没有一处读取**：
  `types.rs:144`（`openai_compatible()` 默认 `false`）/`:152`/`:159`、`anthropic.rs:43`（`true`）、
  `faux.rs:96`（`true`）、`openai.rs:615`（**测试 fixture 自称会推理**）、
  两个 example 里的 `reasoning: false`。
- **CLI 构造的模型从不设 true**：`crates/rsagent/src/main.rs:607-668` 里没有
  `.with_reasoning()`——所以 `--anthropic` 用的是 `AnthropicProvider` 自己的模型
  （`anthropic.rs:43` = `true`），而**所有 OpenAI 兼容模型都是 `false`**。
- **定性：不是缺陷**——公开元数据字段可以只给调用方看。但它是一个
  **「文档承诺没有消费者」**的例子：注释说「是否暴露推理通道」，而请求构造完全不看它。
- **建议二选一**（评审方**不建议为了它动代码**）：要么在文档注释里写明
  「informational; not consulted when building requests」，要么让 J3 的护栏读它。

```
- 状态：已完成 (e73670c)
- 改动：采纳第一种——`Model.reasoning` 的文档注释补一句「Informational metadata for
  callers; it is not consulted when building requests」。未动代码（公开字段，STABILITY 契约）。
- 无新依赖；纯文档注释，门禁四道照跑（全量 304）。
```

### J5 · `tools add` / `remove` 的「保留注释」承诺**零回归保护**（低优先级 · 补回归保护 · **建议做**）

- **状态**：已完成 (1be7fdd) · **成本**：约 10 分钟 · **影响**：低（`toml_edit` 唯一理由零验证）

- **承诺**：`crates/rsagent/src/tools.rs:4-5` 模块文档「`add` and `remove` edit `rsagent.toml`
  in place, **preserving comments and formatting** (`toml_edit`)」；决策记录 **D11**
  （`docs/EXTENSIBILITY.md:521`）把整条理由写成「反序列化 + 重写会把用户手写的注释、空行、字段
  顺序全部抹掉——一次 `add` 就把可读的配置『洗』成机器风格，用户不再敢手改」，并明说
  「**代价是多一个依赖**」。
- **行为本身是对的（评审方实测）**：在临时目录写一份带 3 条注释、1 个空行、刻意排序的
  `rsagent.toml`，跑
  `rsagent --cwd <dir> tools add weather --kind web --url https://example.com/api`
  → **3 条注释、空行、字段顺序全部原样保留**，新条目干净追加在末尾，退出码 0。**承诺成立。**
- **但没有任何测试锁住它**：`crates/rsagent/tests/cli.rs` 里四个相关测试全部从**空目录**或
  **无注释的最小配置**起步——`tools_add_writes_a_valid_entry`(`:1471`)、
  `tools_add_rejects_a_duplicate_id`(`:1507`)、`tools_add_then_remove_round_trips`(`:1548`)、
  `tools_remove_unknown_id_is_an_error`(`:1586`，它写的配置是
  `"[[tools.sources]]\nkind = \"builtin\"\nid = \"core\"\n"`——**一个注释字符都没有**)。
  `crates/rsagent/src/tools.rs`（承载全部编辑逻辑）**自身零测试**。
- **后果**：把 `toml_edit` 换成普通 `toml`（反序列化 + 整体重写）→ **299 个测试全绿**，
  而承诺静默失效、用户的注释被抹掉。
- **为什么这条比 J2 更值得做**（三条）：①它是**用户可见**的承诺，且损失**静默且不可逆**；
  ②它是 `toml_edit` 这个**依赖的唯一理由**，而北极星①是「更少依赖」——**一个理由未被验证的
  依赖，正是未来「最小化」时第一个被清掉的东西**；③补法极便宜，可完全离线。
- **建议工单**（约 10 分钟，无新依赖）：

  ```rust
  #[test]
  fn tools_add_preserves_hand_written_comments() {
      let dir = temp_dir("tools-add-comments");
      std::fs::write(
          dir.join("rsagent.toml"),
          "# keep me\n[agent]\n# and me\nmodel = \"gpt-4o-mini\"\n",
      )
      .expect("write rsagent.toml");

      let output = rsagent()
          .current_dir(&dir)
          .args(["tools", "add", "weather", "--kind", "web", "--url", "https://example.com/api"])
          .output()
          .expect("run rsagent");
      assert!(output.status.success(), "exit status: {:?}", output.status);

      let text = std::fs::read_to_string(dir.join("rsagent.toml")).expect("read rsagent.toml");
      assert!(text.contains("# keep me"), "the header comment was lost: {text}");
      assert!(text.contains("# and me"), "the inline comment was lost: {text}");
      assert!(text.contains("id = \"weather\""), "{text}");

      std::fs::remove_dir_all(&dir).ok();
  }
  ```

  建议再加一条对称的 `tools_remove_preserves_hand_written_comments`（`remove` 走同一条编辑路径）。
- **反向断言的价值**：只断言「新条目在」会**双向**通过（无论用哪种实现）；**只有断言
  「旧注释还在」才能区分 `toml_edit` 与 `toml`。**

```
- 状态：已完成 (1be7fdd)
- 验收证据（两条均 A/B 验证）：
  - tools_add_preserves_hand_written_comments
  - tools_remove_preserves_hand_written_comments（对称，remove 走同一条编辑路径）
    A/B：临时在 add/remove 里把 `doc.to_string()` 的 `#` 行过滤掉（模拟 toml 反序列化+重写）
    → 两条都 FAILED（「the header comment was lost」）
- 一处与工单的偏差：工单的 fixture 用 `[agent]\nmodel = ...`，但 `Config` 是
  `deny_unknown_fields` 且只有 `[tools]`——`[agent]` 不是合法配置（`add` 用 `DocumentMut`
  解析、不校验，故仍能通过，但 fixture 不诚实）。改用**合法** fixture：
  `# keep me\n[tools]\n\n# and me\n[[tools.sources]]\nkind="builtin"\nid="core"`；
  remove 的 fixture 用两条来源，断言 header 注释与**存活的** core 来源保留、weather 消失。
- 无新依赖；完全离线，复用现有 rsagent()/temp_dir()。
- 门禁：fmt ✅ · clippy 0 警告 · 全量 304 · doc 0 告警。
```

### J6 · 决策记录 D9 只记了「不对称」的一半（低优先级 · 文档完整性）

- **状态**：已完成 (e73670c，只改文档) · **成本**：约 5 分钟 · **影响**：低

- `docs/EXTENSIBILITY.md:519`（**D9**）写的是「`web` 来源把『收到任意 HTTP 响应』判为**业务**
  失败，只有 transport 错误才熔断」，理由「HTTP 一旦应答就证明端点可达」。
- **代码事实**：`web` 确实如此——`crates/rsagent-agent/src/sources/web.rs:305-312` 读完 body 后
  **无条件** `record_success()`，再按 `!status.is_success()` 把错误报给模型；文件头 `:17-24`
  明写 4xx/5xx 都是 business。**但 MCP 来源相反**：
  `crates/rsagent-agent/src/sources/mcp_http.rs:239-247` 把 **429 与任意 5xx** 归为
  `CallError::Transport`（**连接类 → 熔断**），文件头 `:22-30` 明写「a 429 or 5xx status (a
  gateway failure, whatever the body says)」；`mcp_stdio` 同。
- **这个不对称是有原则的**：熔断器保护的是**来源**，而一次失败只有在**该来源只有一个端点**时
  才具有「来源健康」的信息量。`web` 每次调用的 URL 都不同（一次 5xx 说明不了来源有问题）；
  MCP 来源是**用户配置的单个端点**（它的 5xx 就是它不可用）。
- **两侧都被测试锁住**（`mcp_http.rs:989-1011` 的 `expect_err("a 429 is a transport failure")`
  + `assert!(error.contains("HTTP 429"))`；`web.rs:639` 的
  `an_http_error_status_is_a_business_failure`），**所以行为不会漂移**。
- **缺口只在决策记录**：D4（「熔断器只统计『连接类』失败」）与 D9 都没有记下
  **什么使一次失败成为连接类**这条原则，而它今天只活在两个模块的文档注释里。风险：后来者读到
  D4 + D9，可能把两个来源「统一」成同一种处理——**测试会拦住，但会被拦在一个已经改坏的提交上**。
- **建议**：在 D9 后补一句（或加一条 D17），把原则写下来——「**一次 HTTP 失败是否算连接类，
  取决于该来源是否只有一个端点**：`web` 在任意 URL 上扇出，故只有 transport 失败才具有来源
  健康的信息量；MCP 来源是单一端点，故 429/5xx 是连接类。」**只改文档。**

```
- 状态：已完成 (e73670c)
- 改动：采纳「在 D9 后补一句」而非新增 D17——把原则折进 D9 的「否决项与原因」列。
  未加 D17 的理由：REVIEW.md 与本文档多处以「决策日志 D1–D16」作为质量陈述，新增编号会让
  这些**范围陈述**立刻过期，正是 G2（不写会腐烂的计数/全称）的同一个坑。
- 原则文字：一次 HTTP 失败是否算「连接类」取决于该来源是否只有一个端点（web 扇出 → 只有
  transport 失败才熔断；MCP 单一端点 → 429/任意 5xx 即连接类），与 D4「非零退出即连接类」同源。
- 无新依赖；纯文档，门禁四道照跑（全量 304）。
```

---

## 8.10 K 组 · 评审方的自我收敛：一条清单项，代替六条零散测试（2026-11-28 空闲轮）

> **这一组的性质不同**：J 组是「去补六个测试 / 改六处文档」；K 组是**评审方对自己产出方式的
> 收敛**——把 J1/J2/J5/J6 归纳成**一个系统性缺口**，并建议用**一条清单项**而不是六次改动来堵它。

### K1 · 把「承诺由什么强制」变成一条 PR 清单项（**建议采纳 · 一条清单项，非代码改动**）

- **状态**：已完成 (e73670c) · **成本**：一行清单项 · **影响**：中（防住所有「第 3 类」新增缺口）

**触发这条思考的事实**：连续三轮空闲普查产出了 J1（三个 flag 零覆盖）、J2（OpenAI 两个采样
参数零断言）、J5（`tools add` 保留注释零回归保护）、J6（决策记录只记了一半）。**它们不是四个
问题，是同一个问题**：*一条被写下来的承诺，没有任何东西会在它被违反时报警。*

**证据就在同一个文件里，相隔四行**（`Cargo.toml:52-55`）：

```toml
# Only the parser is needed; `display` would add a writer we never use.
toml = { version = "0.8", default-features = false, features = ["parse"] }
# Formatting-preserving TOML edits, for `rsagent tools add/remove`.
toml_edit = "0.22"
```

| | `toml`（`:52-53`） | `toml_edit`（`:54-55`） |
| --- | --- | --- |
| 注释承诺 | 「只需要 parser；`display` 会带来一个我们从不使用的 writer」 | 「保留格式的 TOML 编辑，供 `tools add`/`remove`」 |
| **评审方核实** | ✅ **属实**——全树 `toml::` 只出现两次，都是 `toml::from_str`（`crates/rsagent/src/config.rs:108`、`crates/rsagent-agent/src/sources/skill.rs:135`），**没有任何 `to_string`** | ✅ **属实**——实测注释/空行/字段顺序全部保留（见 §8.9 J5） |
| **由什么强制** | **编译器**：`features = ["parse"]` 让 display 代码**根本不参与编译**，误用 `toml::to_string` 会是**编译错误** | **没有**——换成 `toml` 后 **299 个测试全绿**，只有用户的注释消失（**J5**） |
| **会腐烂吗** | **不会** | **会** |

**同一个文件、相隔四行，一条理由是不可腐烂的编译期性质，另一条是无保护运行期行为。**
这就是整个模式。

**由此得出的判据**（评审方建议写进项目自己的机制里）：

> **对每一条写下来的承诺（新依赖的理由、README 的行为描述、决策记录的前提），问一句：
> 它由什么强制？**
> 1. **编译器**——feature flag、类型签名、Cargo 依赖边、lint 门禁（`missing_docs` + Docs job、
>    `unwrap_used` + `-D warnings`）。**安全，不需要测试。**
> 2. **测试**——有测试会在行为被替换时变红。**安全。**
> 3. **没有**——**必须补一个测试，或把它改写成上面两类之一。**

**这个判据解释了本项目已有的成绩**：§2.4 九条不变量里，**1（分层）/ 2 / 3 / 7 / 8 之所以
从不出问题，正是因为它们全属第 1 类**（Cargo 依赖边、签名、`missing_docs` + Docs job）；
而 **A1 / D15 / J1 / J2 / J5 / J6 全部属第 3 类**。**这不是巧合。**

**建议的落点**：`docs/EXTENSIBILITY.md` §8 的 PR 清单（现 13 条）。**加一条**：

```markdown
- [ ] 每条新增的「文档承诺」或「新依赖的理由」，能指出**由什么强制**：
      编译器（feature flag / 签名 / 依赖边 / lint 门禁）、测试、或**没有**。
      选「没有」就必须补一个测试。
```

**为什么建议用清单项而不是六次改动**：①J1/J2/J5/J6 都是第 3 类，清单项**按构造**覆盖它们，
而六次改动只覆盖这六处、下一处仍会漏；②它把负担放在**写下承诺的那一刻**（与北极星⑤
「文档是改动的一部分」同一时点），而不是等评审方在空闲轮里事后捞；③**成本是一行**。

**评审方同时建议：先做 J2 + J5 作为示范**（各约 10 分钟，都是「第 3 类 → 第 2 类」的
最小范例），**再决定 J1 / J3 / J4 / J6 是否值得做**。

> **这不是缺陷，也不是扣分项**——它是评审方对**自己产出方式**的收敛：与其继续逐条捞
> 第 3 类承诺，不如把判据交给项目自己的机制。

```
- 状态：已完成 (e73670c)
- 改动：docs/EXTENSIBILITY.md §8 的 PR 清单新增一条（现 14 条）：每条新增的「文档承诺」或
  「新依赖的理由」，能指出由什么强制（编译器 / 测试 / 没有）；选「没有」就必须补一个测试。
- 判据本身（编译器 / 测试 / 没有）写进了 §8.1 的正文，作为该清单项的展开。
- 示范已验证：J2、J5（本轮）即「第 3 类 → 第 2 类」的两个最小范例，均已 A/B。
- 无新依赖；纯文档，门禁四道照跑（全量 304）。
```

### K1b · 给「不被构建验证」这件事一份显式清单（**建议采纳 · 约 10 行，不写测试**）

- **状态**：已完成 (e73670c，选落点①；**K3 后续把该清单收窄为「结构性无法验证的部分」**——见 §8.10 K3) · **成本**：约 10 行 · **影响**：低（让已知缺口可被预算）

**K1 与 K1b 是同一条建议的两半**：**K1 防住「新的」静默缺口**（写下承诺时就要能说出由什么
强制）；**K1b 把「已有的」静默缺口显式声明出来**。

**现有清单**（评审方已逐条实测，均属「无强制」类）：

| 不被任何东西验证的承诺 | 证据 |
| --- | --- |
| `docs/tool-call-journey.html`、`docs/approval-and-fence.html` **两页图解** | 不在任何基线里；`tests/docs.rs` 只查 `.md` 链接；`cargo doc` 只查 Rust intra-doc 链接。**I1 已证明它确实漂移过** |
| `--anthropic` / `--no-bash` / `--allow-outside-cwd` 三个 flag 的行为 | 唯一引用是 `help_lists_the_flags()` 里「出现在 `--help` 中」的断言（**J1**） |
| OpenAI 侧 `temperature` / `max_tokens` 的写入 | `openai.rs:282-286` 四行零断言（**J2**） |
| `tools add` / `remove` 的「保留注释」 | 四个相关测试全部从空配置起步（**J5**） |
| 决策记录 D9 的失败分类不对称 | 两侧行为有测试，**但这条原则本身没写下来**（**J6**） |

**建议的落点**（二选一，成本都约 10 行）：①在 `docs/EXTENSIBILITY.md` 加一小节
「**不被构建验证的部分**」；②或在两个 HTML 页各加**一行页脚**：「本页是散文说明，**构建中
没有任何东西验证它**；改动它所描述的代码时，请一并更新本页。」

**为什么值得做**：**看不见的缺口会被当作已覆盖，声明过的缺口才能被预算。** 一个知道旅程页
只是散文的读者，会在改循环时顺手重读它；一个以为它是生成物/已验证的读者不会。

**⚠️ 评审方明确考虑并否决了「给两页加一个『符号存在』测试」**，三条理由：
①**它抓不到真正出问题的那一类**——I1 的两处错误都是**散文语义**（把 `Error` 与 `Aborted`
说反、三件事顺序写错），符号一个都没错；
②**自动提取的噪声大**：两页共 **149 个 `<code>` 片段**（`tool-call-journey.html` 82 个、
`approval-and-fence.html` 67 个），按「看起来像标识符」筛出 **45 个候选**，其中
`biased` / `content` / `continue` / `details` / `terminate` / `Start` / `Done` / `Error`
等是字段名、枚举变体或代码片段，**需要一份人工 allowlist**；
③**人工 allowlist 就是快照，会腐烂**——正是 E5 / G1 / G2 那条教训；而且它会让两页**看起来
受保护**，制造**假信心**——这比没有测试更糟。

**评审方实测的正面结果**：那 45 个候选**今天全部真实存在**（含 `word_count`——它是
`crates/rsagent-agent/examples/custom_tool.rs` 与 `crates/rsagent-agent/src/tool.rs:205`
文档示例里的示例工具）。**所以两页的符号层是准的，缺的只是「谁保证它一直准」的答案。**

```
- 状态：已完成 (e73670c)
- 改动：采纳落点①（docs/EXTENSIBILITY.md 新增 §8.1「不被构建验证的部分」），而非②（两个
  HTML 页脚）。理由：K1 的清单项与这份清单是同一机制的两半，放在同一处便于 PR 作者一并看到；
  页面页脚会与 §8.1 重复。§8.1 内含：两页 HTML、J1 三个 flag、J2 采样参数、J5 注释保留、
  J6 D9 不对称、Model.reasoning 六项，各附「为什么没有强制」。
- §8.1 同时记录了评审方**已否决**的「给两页加『符号存在』测试」及其三条理由（散文语义、
  allowlist 噪声、假信心），以免后来者重走。
- 无新依赖；纯文档，门禁四道照跑（全量 304）。
```

### K2 · 「可以发布到 crates.io」这条承诺**没有任何东西验证**，而且**发布出来的 crate 跑测试会失败**（低优先级 · 属「文档承诺 vs 实际」）

- **状态**：已完成 (4f60c97) · **成本**：一行 `exclude` + 一个 CI job · **影响**：低（打包方会踩）

**承诺**：`CHANGELOG.md:34-37`（`## [Unreleased]` 的 Added）——

> **Publishable crate metadata** — each crate declares `keywords`, `categories`, and a
> `readme`, and the intra-workspace path dependencies now carry a `version`, so the three
> crates can be packaged and published to crates.io (in order: `rsagent-ai`,
> `rsagent-agent`, `rsagent`).

**元数据那一半属实**（评审方逐项核实）：三个 crate 的 `Cargo.toml` 都声明了
`description` / `keywords` / `categories` / `readme = "../../README.md"`；
`Cargo.toml:23-24` 的 `rsagent-ai` / `rsagent-agent` 路径依赖**都带 `version = "0.1.0"`**；
workspace 版本 `0.1.0`（`Cargo.toml:10`），三个 crate 用 `version.workspace = true`。
`cargo package --list` 也确实把 `../../README.md` 收进了包（`README.md` 出现在清单里）。

**但没有任何 CI job 跑过 `cargo package`**：`.github/workflows/ci.yml` 的 job 只有
`check`、`docs`、`msrv`、`examples`、`audit`。

**而且发布出来的 crate，测试套件是坏的**：

- `cargo package --list -p rsagent` 的完整清单只有：
  `.cargo_vcs_info.json`、`Cargo.lock`、`Cargo.toml`、`Cargo.toml.orig`、`README.md`、
  `src/{breakers,config,fs,input,log,main,render,session,tools}.rs`、`tests/cli.rs`、
  `tests/docs.rs`。
  **没有 `STABILITY.md`、没有 `CHANGELOG.md`、没有 `LICENSE`、没有 `docs/`。**
- `crates/rsagent/tests/docs.rs:14-16` 的 `repo_root()` 是
  `Path::new(env!("CARGO_MANIFEST_DIR")).join("..").join("..")`。在从 crates.io 解开的包里，
  这是 registry 的 `src/` 目录（`cargo vendor` 布局下则是 vendor 目录的上一级），
  **不是仓库根**。
- 于是 `the_public_api_table_matches_the_crate_roots`（`:165`）的
  `fs::read_to_string(root.join("STABILITY.md")).expect("read STABILITY.md")` → **panic**。
- `every_relative_markdown_link_resolves`（`:80`）会 walk `../..`：它**必然扫到包内那份
  `README.md`**（包目录是 `../..` 的后代），而 README 的六个相对链接
  （`STABILITY.md`、`CHANGELOG.md`、`LICENSE`、`docs/ARCHITECTURE.md`、
  `docs/EXTENSIBILITY.md`、`docs/tool-call-journey.html`）**目标全都不在包里** → **失败**；
  同时它还会扫到 registry 里**其他所有 crate** 的 markdown，**结果取决于用户机器上缓存了
  哪些 crate**。

**为什么 `cargo publish` 不会发现它**：`cargo package` 的校验是**构建**，不是 `cargo test`。

**谁会真的踩到**：在 vendored / published 源码上跑 `cargo test` 的打包方——nixpkgs、Debian、
Homebrew、Fedora、AUR 的 recipe 都这么做。**不会影响的**：把 crate 当依赖用的普通用户
（不会跑它的测试），以及 `cargo publish` 本身（会成功）。

**建议（两条，都很小）**：

1. **主修**：把 `tests/docs.rs` 从 `rsagent` 的包里排除——它是**工作区完整性测试**，不是
   crate 测试（它读 `STABILITY.md` 和 `crates/rsagent-ai/src/lib.rs`）。在
   `crates/rsagent/Cargo.toml` 的 `[package]` 加一行 `exclude = ["tests/docs.rs"]`，
   并加一句注释说明理由。
2. **可选**：CI 加一个 `package` job，按依赖顺序对三个 crate 跑 `cargo package --allow-dirty`。
   它抓不到本条的测试失败，但能抓住 readme 路径、漏文件这类**打包**回归。

**为什么不建议「文件不存在就静默跳过」**：那会让这个测试**在仓库里也可能悄悄不跑**，
正是 K1 要防的那类静默缺口。（若坚持让该测试留在包里，正确做法是让 `repo_root()` 能识别
两种布局，并在包内**明确报错**说「此测试只能在仓库里跑」——但排除更简单，也符合
「一条明显路径」。）

**评审方的验证边界**：`cargo package` 在本机**无法完成**（需要 registry 索引，报
`download of config.json failed … SEC_E_NO_CREDENTIALS`），所以本条的依据是
`cargo package --list` 的完整清单 + 逐行读 `tests/docs.rs`，**不是**真跑一次解包后的测试套件。
「两个测试会失败」是从这两项推出的，**未做端到端复现**。

```
- 状态：已完成 (4f60c97)
- 主修：crates/rsagent/Cargo.toml 的 [package] 加 `exclude = ["tests/docs.rs"]`（附注释）。
  验证：`cargo package --list -p rsagent --allow-dirty` 的清单中 `tests/docs.rs` 已消失
  （此前 16 项含它，现 15 项）。未采纳「文件不存在就静默跳过」——那会让该测试在仓库里也
  可能悄悄不跑，正是 K1 要防的静默缺口。
- 可选 job 已做：.github/workflows/ci.yml 新增 `package` job，按依赖顺序对三个 crate 跑
  `cargo package --list`。
- **一处比工单更强的实测结论**：`cargo package`（含 `--no-verify`）对 `rsagent-agent` /
  `rsagent` **必然失败**——它们的路径依赖带 `version`，打包时被改写成 registry 依赖，而
  `rsagent-ai` / `rsagent-agent` 尚未发布到 crates.io（实测报 `no matching package named
  rsagent-ai`）。**故 CI job 只能用 `--list`**（它不解析 registry，且会校验 readme 路径——
  实测把 readme 改成不存在的路径会报 `readme ... does not appear to exist`）。
- 无新依赖；纯配置 + CI，门禁四道照跑（全量 304）。
```

### K3 · §8.1 的「不被构建验证」表在**同一次提交里**就过期了（低优先级 · 纯文档措辞）

- **状态**：已完成 (7d86b82，采用建议 (a) 拆表) · **成本**：约 10 分钟 · **影响**：低（防同类腐烂）

**证据**：`docs/EXTENSIBILITY.md` §8.1 的表（`:566-573`）由 `e73670c`（14:42:24）写入，而关闭
其中三条的测试由 `1be7fdd`（14:42:17）写入——**相隔 7 秒，且测试在先**。也就是说，表里几行
断言的事实，在表被写下的那一刻**就已经不成立**：

| 表里的行 | 表说 | 同轮的测试 |
| --- | --- | --- |
| `--anthropic` / `--no-bash` / `--allow-outside-cwd` 三个 flag 的行为 | 「唯一引用是『出现在 `--help` 中』的断言」 | `the_anthropic_flag_names_its_own_env_var` 已覆盖 `--anthropic`——**三行里 1 行失效**（`--no-bash` / `--allow-outside-cwd` 仍成立） |
| OpenAI 侧 `temperature` / `max_tokens` 的写入 | 「四行零断言」 | `a_custom_temperature_and_max_tokens_reach_the_request_body` + `sampling_knobs_are_absent_unless_set`——**该行完全失效** |
| `tools add` / `remove` 的「保留注释」 | 「相关测试全部从空配置或无注释的最小配置起步」 | `tools_add_preserves_hand_written_comments` + `tools_remove_preserves_hand_written_comments`——**该行完全失效** |
| 决策记录 D9 的失败分类不对称 | 「这条原则本身只活在两个模块的文档注释里」 | 同一次 `e73670c` 已把原则写进 **D9 本身**——**后半句失效** |

**为什么会发生（比这条本身值钱）**：§8.1 的表把**两类完全不同**的东西混在了同一张表里：

1. **结构性无法验证**——两个 HTML 图解页的散文、`Model.reasoning` 的「informational」性质、
   D9 的散文原则。**它们永远不会有测试，行是稳定的。**
2. **尚未验证**——J1 的 flag、J2 的写入、J5 的注释保留。**这些是工单，货架期以天计。**

第 2 类一被关闭，表就腐烂——**而同一次提交正好关闭了它们**。这是同一失败模式的**第四次**出现
（E5 写死「230 tests」→ G1「只在这三处」→ G2「the sharing is real」→ §8.1），
也是**腐烂最快的一次（0 秒）**。

**建议（纯文档，二选一）**：

- **(a) 推荐——拆表**：§8.1 只保留第 1 类（结构性无法验证，稳定）；第 2 类不在契约文档里维护，
  改指 `docs/ACTIONS.md` §8 / §8.10——**那里本来就有状态跟踪**（「待办 / 已完成 (commit)」），
  而且是唯一会随工作推进而更新的地方。
- **(b) 最小改动**：保留表，但把第 2 类每行改成「**尚未**验证（截至 `<commit>`）」并加一句
  「本条一旦有测试即从本表删除」——**但这仍是一份快照，仍会腐烂**，只是腐烂得慢一点。

**为什么不建议更重的修法**：给表加自动校验需要一份「哪些承诺已被验证」的机器可读来源，而
**那本身就是又一份会腐烂的快照**（K1b 已论证过：为两页图解加符号测试会制造假信心）。
**这里的正确动作是缩小声明的范围，不是给它加机器。**

**验证边界**：本条依据 `git show e73670c` / `git show 1be7fdd` 的时间戳与内容，以及
`git log -1 -- docs/EXTENSIBILITY.md` = `e73670c`（**该表此后未再被更新**）。

```
- 状态：已完成 (7d86b82)
- 改动：采纳建议 (a)（拆表），标题由「不被构建验证的部分」改为「结构性无法验证的部分」。
  §8.1 只保留**结构性**第 3 类（两页 HTML、Model.reasoning 的 informational 性质、D9 的散文
  原则）；J1 的 flag / J2 的写入 / J5 的注释保留**三行删除**（前两条已有测试、第三条已由
  J1a+J1b 覆盖，且即便未覆盖也属「工单」类，不该在契约文档里维护）。
- 新增一句规则（而非机制）：「**要声明范围，不要复制状态**」——工项状态指向 ACTIONS.md §8/§8.10。
  未采纳建议 (b)（保留表 + 标「尚未验证 (截至 commit)」）：评审方已指出那仍是一份会腐烂的快照。
- 同步更新 CHANGELOG.md 里 §8.1 的措辞（「nothing verifies」→「nothing **can** verify」）。
- 无新依赖；纯文档，门禁四道照跑 + 契约文档另跑 `cargo test -p rsagent --test docs` ✅ 2 passed。
```

---

## 9. 已核实无需改动（评审方实测通过）

> **用途**：记录评审方**实际验证过、结论是「没问题」**的项。这样未来的评审轮次不必重复
> 检查，也让项目负责人知道这些承诺是**站得住**的——而不只是「没发现问题」。
>
> 本节只列**实测过**的项；没查过的不写进来。

| 核实项 | 方法 | 结论 |
| --- | --- | --- |
| CI 与 AGENTS.md 的四道门禁是否对齐 | 实读 `.github/workflows/ci.yml`（70 行） | ✅ 对齐：三平台 fmt/clippy/test + `Docs`（`-D warnings`）+ `MSRV (1.95.0)`；全程 `--locked` |
| README 宣传的 4 个 example 是否真能跑 | 逐个 `cargo run --example` | ✅ 全部 `exit 0` 且输出合理（`headless`/`custom_tool`/`custom_provider`/`end_to_end`） |
| `STABILITY.md` 指向 README 的三个契约锚点是否有效 | 按 GitHub 锚点算法核对 README 标题 | ✅ 三个锚点均正确（含 `#tool-sources-rsagenttoml`——算法会去掉点号）。**坏的是路径前缀，见 D8** |
| 「六种 `kind`」的声称是否与实际一致 | 比对 `SourceKind::ALL` | ✅ 一致（Builtin/Local/McpStdio/McpHttp/Skill/Web） |
| README 的 `rsagent.toml` 示例字段是否都真实存在 | 比对 `config.rs::SourceConfig`（16 字段） | ✅ 示例里出现的键**全部**存在于结构体；`Config`/`Tools` 都是 `deny_unknown_fields`，**照文档写不会解析失败** |
| README 的 `skill.toml` 示例字段是否都真实存在 | 比对 `skill.rs::ToolConfig`（6 字段） | ✅ 完全一致：`name`/`description`/`command`/`args`/`parameters`/`requires_approval` |
| 全仓库 markdown 相对链接完整性 | 扫 17 个 `.md` 的全部相对链接 | ✅ **D8 修好后 0 处断链**（`tests/docs.rs` 已把它变成 CI 检查） |
| README 说两个 HTML 图解页含「**真实的函数名与事件名**」 | 从两个 `.html` 提取标识符，逐个比对源码（2026-11-20 11:49） | ✅ **全部命中**：15 个函数名（`run_turns`/`run_loop`/`run_one`/`stream_turn`/`run_tool_calls`/`execute_one`/`check_approval`/`probe_health`/`compact_context`/`build_context`/`inject_steering`/`resolve_within`/`truncate_result` 等）与**全部 14 个 `AgentEvent` 变体**都仍存在于源码；`ToolUse` 亦为真实的 `StopReason::ToolUse` |
| **D6**：平台差异是否真的只在 `platform.rs` | 扫全树 `#[cfg(`，逐个确认是否在测试模块内（2026-11-20 13:19） | ✅ **不变量成立**：业务代码中除 `platform.rs`（3 处）外**没有任何平台 `#[cfg]`**。`subprocess.rs:184/190` 的两处在 `#[cfg(test)] mod tests` 内，是跨平台测试夹具（`cmd /C start` vs `sh -c sleep`），**不属业务代码**。 |
| **§2.4 不变量 1**：分层是否单向 | 扫三个 `Cargo.toml` **全文**（含 `dev-`/`build-dependencies`）的 rsagent-* 依赖边（2026-11-20 16:19） | ✅ **成立且由编译器强制**：`rsagent-ai` 无 rsagent-* 依赖；`rsagent-agent` 只依赖 `rsagent-ai`；`rsagent` 依赖下面两层。**测试依赖里也没有向上边**。因为这是 Cargo 依赖边，不声明就无法 `use`——**不变量 1 不是君子协定，是编译错误**。 |
| **§2.4 不变量 3**：工具失败用 `Err(String)` | 读 `Tool::execute` 的签名（2026-11-20 16:19） | ✅ **由类型强制**：`execute` 返回 `Result<ToolResult, String>`，把失败塞进 `Ok` 的 `content` 需要刻意为之。**编译器层面成立。** |
| **§2.4 不变量 7**：公开 API 有文档注释 | 确认 CI 的 `Docs` job 与 lint（2026-11-20 16:19） | ✅ **由门禁强制**：`missing_docs` lint + `RUSTDOCFLAGS="-D warnings"` 的 `Docs` job；`missing_errors_doc` 亦已开启（见 `Cargo.toml` 的 `[workspace.lints]`）。 |
| **§2.4 不变量 2**：新增 enum 变体前确认 `non_exhaustive` | 枚举全部公开 enum 及其标记状态（2026-11-20 16:49） | ✅ **无违规**：14 个公开 enum 中 8 个已标（`AgentEvent`/`StreamEvent`/`ErrorReason`/`SourceKind`/`SourceHealth`/`CatalogError`/`AgentError`/`ContentBlock`/`Message`/`StopReason`）；未标的 6 个（`Permission`/`ThinkingLevel`/`Modality`/`BreakerState`/`PathFence`/`FauxBlock`）都是**闭合集**。`STABILITY.md` 的政策表述（「在**可能新增变体处**标」）与现状**一致**——全量标记会给用户强加 wildcard 分支的成本，换不到收益。 |
| **§2.4 不变量 8**：「两条通道」是否都给出原因 | 回读 `agent.rs` 的 `StopReason::Error` 分支与 `StreamEvent` 转发（2026-11-25 02:00） | ✅ **成立**：① `Agent::error_message()` —— `last_error` 在 `agent.rs:432` 被写入；② **错误事件** —— 每个 `StreamEvent` 都经 `agent.rs:500` 转发为 `AgentEvent::MessageUpdate`，**包括 `StreamEvent::Error`**，另有 `TurnEnd`（其 message 的 `stop_reason == Error`）。调用方写 `prompt(..).await?` 与只渲染事件的 UI **都能看到失败原因**。 |
| README 的 CLI 选项清单与真实 `--help` 是否对得上 | 把 README 全部 40 个长选项与 `main.rs`（26 个 `#[arg`）+ `tools.rs`（11 个）的实际声明逐一比对（2026-11-27 06:00） | ✅ **无幽灵选项**：README 里 5 个「查无此选项」**全是误报**——`--call`/`--describe` 是 **`local` 工具程序自己的协议**（`README.md:259`、`:269`、`:356`），`--strict` 是 `rsagent.toml` 片段里**外部工具的固定参数**（`:345`），`--workspace`/`--example` 是 cargo 命令（`:57`、`:38`）。反向亦无遗漏：4 个未列出的真实选项（`--description`/`--method`/`--requires-approval`/`--timeout`）被 `README.md:439` 一句 **`Run rsagent tools add --help` for the per-kind fields** 明确**委托给 `--help`**。 |
| README 的「Built-in tools」表（8 行 × 3 列）是否与代码一致 | 比对 `permission()` / `requires_approval()` 的实际返回值（2026-11-27 06:00） | ✅ **逐格准确**：类别列与 `permission()` 完全一致（`read_file`/`list_dir`/`search`/`glob` → `Read`，`webfetch` → `Network`，`write_file`/`edit_file` → `Write`，`bash` → `Exec`）；审批列「yes」的正好是四个，与 `requires_approval()` 的四处覆写（`tools.rs:241/305/660/778`）一一对应。**且类别列已被测试锁死**——`tools.rs:1146-1155` 有一张从 `builtin_tools()` 实时构建的**真值表**做断言，README 想漂移也漂不了。 |
| `docs/approval-and-fence.html` 的「谁守哪段」**矩阵**与「围栏不是沙箱」论断（标识符本身已于 2026-11-20 核过，见上一行） | 逐格比对 8 工具 × 3 列 = 24 格 + 回读 `resolve_within` 实现与全部 6 处调用点（2026-11-27 06:00） | ✅ **24 格全对**：围栏列 ✓ 的恰是四个只读工具——`resolve_within` 的调用点**只有** `tools.rs:153`（read_file）/`:389`（list_dir）/`:464`（search）/`:571`（glob），而 `write_file`（`:253`）与 `edit_file`（`:322`）确实走 `context.resolve()`；顺序执行列 ✓ 的恰是 `is_sequential()` 覆写的 `write_file`/`edit_file`/`bash`。论断「没有围栏时直接返回 `resolve(path)`，有围栏才做 `canonicalize` + `starts_with` 两步，路径不存在明确报错」与 `tool.rs:116-139` **逐句吻合**。 |
| `docs/tool-call-journey.html` 的 **11 步旅程**与其中的具体数字/规则 | 逐步回读 `agent.rs` 的 `prompt`/`run_loop`/`run_turns`/`stream_turn`/`run_tool_calls`/`check_approval`/`execute_one` + `provider.rs::Models::stream`（2026-11-27 14:00） | ✅ **绝大部分准确**：11 步里 **9 步全对**；`context_budget()` = `context_window / 4 * 3`（`agent.rs:872-877`）✓；`MAX_TOOL_RESULT_CHARS = 32_000`（`agent.rs:995`）✓；「审批先于 start」（`agent.rs:544-545` 注释 + `:550-556` 的顺序）✓；`is_sequential` 整批串行（`agent.rs:569-573`）✓；`needs_prompt` 才发 `ToolApprovalRequest`（`agent.rs:710-716`）✓；7 个源码文件全部存在 ✓；`Models::stream` 按 `model.provider` 路由 ✓。**但第 6 步的警告框与第 3 步的顺序不符 → 见 §8.8 的 I1。** |
| `--model` 在测试里 **0 引用**，是不是漏了覆盖 | 跑 `--faux --model bogus` 与 `--faux --model claude-sonnet-4-20250514`，并回读 `main.rs:664-668`（2026-11-27 22:00） | ✅ **是合理的**：`--faux` 下 model key 被**固定为 `"faux-1"`**（`--model` 被忽略），两种取值都 exit 0；真实 provider 又需要网络。**唯一可离线测的切片与 `--anthropic` 重合**（缺 key 时报哪个变量），已并入 **J1a**。 |
| 「未知 model id → 拿不到 `context_window` → **压缩静默失效**」（评审方的怀疑） | 读 `types.rs:127-146` 与三个 provider 的 `Model` 构造（2026-11-27 22:00） | ❌ **怀疑不成立**：**窗口由 provider 决定，不由 model id 决定**——`Model::openai_compatible()` 无论 id 是什么都设 `context_window: 128_000` / `max_tokens: 16_384`；`providers/anthropic.rs:41` 设 `200_000`；`faux.rs:94` 设 `128_000`。**不存在「随便传个 model 就关掉压缩」这回事。** |
| `.env` 能不能改写端点/凭据（首轮 H7 的残留面） | 回读 `main.rs:188-231` 的 `PROTECTED_ENV` 与 README 的信任边界段落（2026-11-27 22:00） | ✅ **文档与实现一致，不构成缺陷**：`const PROTECTED_ENV: &[&str] = &["RSAGENT_BASE_URL", "RSAGENT_USER_CONFIG"];` 会移除**由 `.env` 新引入的**受保护变量并打印一行说明；**`RSAGENT_API_KEY` 故意不在名单**——`README.md:85-93` 就教用户把 key 放进 `.env`，`README.md:655-659` 的表格标出哪两个「Not read from `.env`」，`README.md:662-670` 有 Trust boundary 免责声明。**残留风险已被该声明覆盖，封堵它会破坏文档推荐的主流程。** |
| `cli.rs:304-327` 的 `tuning_flags_are_accepted` 是不是「**因错误原因通过**」的测试（D3 修过的那类） | 回读该测试全文，并与 D3 的判定标准对照（2026-11-28 02:00） | ❌ **不是**：它断言 exit 成功 + stdout 含 `(faux) you said: hi`，**没有**声称验证了取值。名字是**诚实的**——「accepted」不是「applied」。**D3 修的是「名字/意图与断言不符」，这条不属该类。** 真正的缺口是「**没有人测 applied**」→ 立为 **J2**。 |
| CLI 是否真的把 `--temperature` / `--max-tokens` / `--thinking` 传进了 `StreamOptions` | 回读 `main.rs:687-693` 并 grep 全文件的 `conflicts_with`/`requires`（2026-11-28 02:00） | ✅ **映射正确**：`api_key`/`temperature`/`max_tokens`/`thinking` 四个字段都来自 `cli`，**无交叉校验**（全文件只有 `:105` 一处 `requires = "faux"`）。**行为是对的，只是没有测试锁住它**——故只立 J2，不记缺陷。 |
| Anthropic 的「thinking 与自定义 temperature 互斥」护栏是否真实存在且被测 | 回读 `anthropic.rs:315-324` 与 `:781-812` 的三条断言（2026-11-28 02:00） | ✅ **存在且被锁死**：注释明写二者在 Messages API 上互斥，代码在 thinking 开启时**丢掉 temperature**；测试断言 `body["temperature"] == 0.5`（off 时保留）、`body.get("temperature").is_none()`（开启时丢弃）、budget 严格小于 `max_tokens`。**OpenAI 侧没有对应护栏 → J3。** |

> **§2.4 核实的覆盖情况（2026-11-25 汇总）**：九条不变量中，
> **1 / 2 / 3 / 7 / 8 已逐条实测**（见上表各行）；**5 / 6 由 `tool_conformance.rs` 覆盖，
> 但仅限内置工具**（E7 已把该范围写准）；**4 的 violation 实例即 A1，已修**；
> **9（rule of two）不可机械检查**，属人工判断。**没有未核实的条目。**
| **D15**：默认 `exec` 是否真是「最严」 | 比对 `tool.rs` 默认值与 4 个类别的语义（2026-11-20 12:49） | ❌ **不成立** → 已立为 **E6**（类别非全序，`--allow exec` 会放行未分类工具）。**这是本轮唯一发现的决策日志漂移。** |
| **D1**：不做动态库插件 | 全仓库所有 `Cargo.toml` grep `crate-type`/`cdylib`/`dylib`（2026-11-28） | ✅ **成立**——**零命中**，没有任何 crate 声明非 `lib`/`bin` 的产物类型 |
| **D10**：`--json` 用 `derive(Serialize)` + 内部标签 `type` + camelCase | 读 `crates/rsagent-agent/src/event.rs:10-22`（2026-11-28） | ✅ **成立**——`#[derive(Debug, Clone, Serialize)]` + `#[serde(tag = "type", rename_all = "camelCase", rename_all_fields = "camelCase")]`，与 D10 逐字吻合；文档注释（`:12-14`）也写明了「internally tagged object (`{"type": "turnEnd", ...}`)」 |
| **D12**：熔断器状态用**墙钟秒**持久化，而非 `Instant` | 读 `crates/rsagent-agent/src/breaker.rs` 的字段与 `restore()`（2026-11-28） | ✅ **成立**——`:45` `pub opened_at_unix: Option<u64>`、`:47` `pub cooldown_secs: u64`（`#[serde(rename_all = "camelCase")]`），`:251` `inner.cooldown = Duration::from_secs(report.cooldown_secs)`，`:260-261` 用 `unix_now()` 反推已过时间；另有 4 条测试（`:457`/`:458`/`:472`/`:489`） |
| **D11**：`tools add`/`remove` 用 `toml_edit` 原地编辑以保留注释 | 实测：带 3 条注释 + 空行 + 刻意排序的 `rsagent.toml` 跑一次 `tools add`（2026-11-28） | ⚠️ **行为成立**（注释/空行/顺序全部原样保留，退出码 0）**但零回归保护** → 已立为 **J5**：四个相关测试全部从空配置或无注释的最小配置起步，换掉 `toml_edit` 会让 299 个测试全绿 |
| **D9**：`web` 把「收到任意 HTTP 响应」判为业务失败 | 读 `web.rs:305-312` 与 `mcp_http.rs:239-247`（2026-11-28） | ⚠️ **对 `web` 成立**（读完 body 后无条件 `record_success()`，再按 `!status.is_success()` 报错），**但只记了不对称的一半** → 已立为 **J6**：MCP 来源把 429/5xx 判为连接类，这条原则只活在模块文档注释里 |
| `Cargo.toml:52-53`：`toml` 只要 parser（`default-features = false, features = ["parse"]`） | 全树 grep `toml::`（2026-11-28） | ✅ **成立且不可腐烂**——`toml::` 只出现两次，都是 `toml::from_str`（`crates/rsagent/src/config.rs:108`、`crates/rsagent-agent/src/sources/skill.rs:135`），**零 `to_string`**；且 feature flag 让 display 代码**根本不参与编译**，误用即**编译错误**。**这是「编译器强制的承诺」的样板，与 `toml_edit`（J5，无强制）相隔四行，见 §8.10 K1** |
| `Cargo.toml:44-48`：`reqwest` 用 `rustls-tls` 而非默认 TLS | 查 `Cargo.lock` 是否有 `native-tls`/`openssl`（2026-11-28） | ✅ **成立**——**`native-tls` 与 `openssl` 均不在锁文件里**，只有 `rustls` 与 `ring`；`default-features = false` 生效。同为**编译期/依赖图强制** |
| 依赖规模（北极星①「更少依赖」） | 数 `Cargo.lock` 的 `[[package]]` 条目（2026-11-28） | ✅ **178 个包**（含全部传递依赖）。**文档里没有任何地方写死这个数字**——符合「不要写快照」的教训 |
| 两个 HTML 图解页里的**符号**是否真实存在 | 提取两页全部 `<code>` 片段并按「像标识符」筛选后逐一回查（2026-11-28） | ✅ **成立**——两页共 **149 个 `<code>` 片段**（`tool-call-journey.html` 82 / `approval-and-fence.html` 67），筛出 **45 个候选标识符**，**全部真实存在**（含 `word_count`，出自 `crates/rsagent-agent/examples/custom_tool.rs` 与 `crates/rsagent-agent/src/tool.rs:205` 的文档示例）。**但两页都没有任何「本页不被构建验证」的声明**（grep `not a contract`/`not verified`/`unverified`/`not gated` 无命中）→ 见 §8.10 **K1b** |
| 三个 crate 的**发布元数据**是否齐全（`CHANGELOG.md:34-37` 的承诺） | 逐文件读 `crates/*/Cargo.toml` + 读 `Cargo.toml:9-24`（2026-11-30） | ✅ **成立**——三个 crate 都有 `description` / `keywords`（各 5 个）/ `categories`（各 2 个）/ `readme = "../../README.md"`；workspace 版本 `0.1.0`（`Cargo.toml:10`），三个 crate 用 `version.workspace = true`；`Cargo.toml:23-24` 的 `rsagent-ai` / `rsagent-agent` 路径依赖**都带 `version = "0.1.0"`**（正是 CHANGELOG 承诺的那点） |
| `readme = "../../README.md"` 能否被 `cargo package` 正确收进包 | `cargo package --list -p rsagent-ai` / `-p rsagent`（2026-11-30） | ✅ **成立**——两个 crate 的清单里**都有 `README.md`**，cargo 会把它从仓库根拷进包内。**但同一个清单也暴露了 K2**：包里**没有 `STABILITY.md` / `CHANGELOG.md` / `LICENSE` / `docs/`**，而 `tests/docs.rs` 在包内会去读它们 → 见 §8.10 **K2** |
| **K2 的修复是否真的生效** | 重跑 `cargo package --list -p rsagent`（2026-11-30，`4f60c97`） | ✅ **生效**——清单从 16 项降为 **15 项**，`tests/docs.rs` **已消失**（`$l -match 'docs\.rs'` → 不命中） |
| **包内剩下的 `tests/cli.rs` 能否在包外跑通** | 逐行 grep `crates/rsagent/tests/cli.rs` 的 `env!` 与 `../` 用法（2026-11-30） | ✅ **自足**——`env!` 只有 `CARGO_BIN_EXE_rsagent` 与 `CARGO_PKG_VERSION`（包内均有效）；grep `../` / `CARGO_MANIFEST_DIR` / `STABILITY` / `CHANGELOG` **只命中注释**，无一处读仓库文件。**故 K2 的修复是完整的，不只是「少跑一个文件」** |
| J/K 轮的**门禁**是否与执行方自报一致 | 评审方独立跑四道门禁 @ `4f60c97`（2026-11-30） | ✅ **一致**——fmt 干净 · clippy 0 警告 · **304 / 304**（28+69+2+125+36+7+2+7+20+3+1+2+2）· doc 0 告警 |
| J/K 轮的**护栏** | `git diff 473a47c..HEAD -- crates/` 找 `#[allow]`/`#[expect]`；`git diff` 找新依赖（2026-11-30） | ✅ **干净**——零 `#[allow]`/`#[expect]`；`Cargo.toml` 的唯一改动是 `exclude` 键，**无新依赖**；无 `unsafe`/`TODO`；无无关重构 |

**一处刻意不记的观察**：`rsagent.toml` 的 `only` 字段是真实存在的（`SourceConfig.only`），
但 README 只在正文提到「`--tools` replaces a built-in source's `only`」，**未放进示例**。
评审方判断这**过于次要，不记为任务**——正文已确立该字段存在，读者可推知写法；
为一个「示例可以更全」的观察单开一条会让清单失真。**此处记录以备查，不建议动手。**

**⚠️ 一处已从「空白」变成「已发生」的缺口（2026-11-27 更新）**：`docs/*.html` 两个图解页
**不受任何门禁保护**——`tests/docs.rs` 只检查 `.md` 的链接，`cargo doc` 只检查 Rust
intra-doc 链接。**HTML 里的符号若随重命名过期，没有任何东西会报警。**

评审方 2026-11-20 核过两页的**标识符**（全对），2026-11-27 核过 `approval-and-fence.html`
的**语义矩阵**（24 格全对）；但同一天核 `tool-call-journey.html` 时**真的发现了两处漂移**
（见 §8.8 的 **I1**：第 6 步把 `Error` 与 `Aborted` 的性质说反了；第 3 步的三件事顺序写错）。
**漂移的不是标识符，是散文里的语义**——而「检查符号是否存在」这类门禁**抓不到这种漂移**。

**结论修正**：这不再是「将来可能悄悄漂移的点」，而是**已经漂移过、且没有任何机制会再发现它**的点。
若要补，需要的是「**把 HTML 里的语义断言也变成测试**」（代价高、易脆），而不是「检查符号存在」。
**评审方的建议仍是暂不为它新增工作**，但把它从「空白」升级为**已知风险**：
**以后改 `agent.rs` 的错误路径或回合顺序时，记得有人要手改这两个 HTML。**

**另一处措辞不精确（非缺陷，不建议改）**：`AGENTS.md` 写「Platform differences
(**the only `#[cfg]` in the tree**)」，字面上不准确——`#[cfg(test)]` 遍布各文件，
`subprocess.rs` 的测试夹具还有两处 `#[cfg(windows)]`/`#[cfg(not(windows))]`。
**但 D6 的实质不变量（业务代码不携带平台 `#[cfg]`）是成立的**（已核实，见上表），
读者也不会被误导成「`#[cfg(test)]` 被禁」。**属措辞松散，不值得开任务。**

**§2.4 的强制力分布（值得记录的模式）**：把九条不变量按「由谁保证」分类后，出现一个
清晰的分界——
- **编译器强制**：不变量 1（分层，Cargo 依赖边）、3（`Err(String)`，类型签名）；
- **门禁强制**：不变量 7（文档，`missing_docs` + `Docs` job）；
- **只有测试能覆盖**：不变量 4/5/6（审批一致、命名、schema）——**而它们恰好是唯一出过
  真实问题的**（A1 违反不变量 4 却无人发现）。
- **不可机械检查**：不变量 2（流程规则）、8（语义）、9（rule of two）。

**这个分布正是 E7 的论据**：机械检查已在做它们该做的事，**缺口精确地落在「只有测试能覆盖」
的那一类**——所以应该**扩大 conformance 测试的范围**，而不是逐个人工评审。

> **更正（2026-11-30，评审方自纠）**：这一句的**结论已被 E7 的实际决议推翻**——执行方选了
> **(a)**（把 `tool_conformance.rs` 的声明范围收窄到内置工具），理由是审批与命名检查**基于
> 工具名**，而 MCP 工具名来自远端，`snake_case` 不能强加给服务端自报的工具。**上文的分布
> 分析仍然成立**（缺口确实落在「只有测试能覆盖」那一类），但**「扩大 conformance 范围」这个
> 具体动作是错的**。保留原文以便追溯。

---

### ⚠️ 评审方工具链的第 3 个坑：`review-watch.txt` 的哈希不可比对（2026-12-02）

**背景**：评审方自 2026-11-19 起一直用 `.workbuddy/review-watch.txt` 的两行 SHA-1
判断「我的意见是否已被执行方处理」（§5 的核对方法，原文见该处）。

**实测结论：这个核对方法不成立。** 当前标记为
`804193fb820a349ce9316e211b887b2b052e8719` / `3a92ca4dd7bb924d4fcbdc2e4f0b77b97b4b866c`，
四条证据各自独立地否定了「它是 `git hash-object` 值」这个假设：

| # | 检验 | 结果 |
| --- | --- | --- |
| 1 | `git hash-object docs/REVIEW.md docs/ACTIONS.md`（当前） | `f827850d…` / `2e7e28c9…` —— **不等** |
| 2 | `git cat-file --batch-all-objects --batch-check` 全库扫描 | 这两个对象**根本不在对象库里** |
| 3 | 遍历 `git rev-list --all -- docs/REVIEW.md docs/ACTIONS.md` 的**全部 108 个历史 blob** | **没有一个匹配**（含 `c02d845`/`6e40649`/`473a47c`/`87f8a89`/`8040a49` 等每一版） |
| 4 | 两个文件的**原始字节 SHA-1**（`9bb1413c…` / `ba0568cb…`） | **也不匹配** |

**影响（比发现本身重要）**：过去十几轮里，评审方多次写下「标记与我的哈希**不一致** →
说明意见仍在执行方队列中」。由于两个值**不可比**，这个判断**永远为真**，
因此**从未携带任何信息**——它把一个恒真的句子写成了证据。

**标记是活的**（从 `c3b3da04…`/`eba3d2fd…` 变到 `804193fb…`/`3a92ca4d…`），
所以它确实被更新过，只是**语义未知**（可能是执行方工作副本的中间态，或另一种规范化后的摘要）。

**修正后的做法**：
- 触发与判据一律回到 **`git log <上次评审提交>..HEAD`**（§5 触发器）；
- 标记**只**用作「有没有变过」的粗判，**不再**据它断言「已处理 / 未处理」；
- 若执行方希望保留这份回执，**请让它写 `git hash-object` 的输出**；否则建议删掉——
  一个永远不等的比对只会误导下一个读它的人。

**这是评审方工具链的第三个坑**（前两个：`Get-Content` 在本环境错误解码 UTF-8；
shell 往返编辑会加 BOM），三者同源：**工具给出的信号看似可信，但没有验证过它的语义就拿来当证据。**

