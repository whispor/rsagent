# 代码审查报告 · rsagent

> **快照**：2026-11-30，代码基线 commit **`4f60c97`**（工作区干净），
> 契约文档基线 **`e73670c`**（双基线口径见 §3.13 与 ACTIONS.md §5）。
> 第二十一轮里**两个基线同时移动**：`crates/`、`.github/`、`Cargo.toml`、`README.md`、
> `CHANGELOG.md`、`docs/EXTENSIBILITY.md` 全部有改动——
> **四道门禁已在 `4f60c97` 上全量重跑**（§1，**304 / 304**）。
> **性质**：独立审查，只读，未修改任何代码。本文是审查记录，**不是**项目契约；
> 契约见 [STABILITY.md](../STABILITY.md)。**可执行改进清单见 [ACTIONS.md](ACTIONS.md)**。
> **方法**：通读全部 Rust 源码、全部 Markdown 文档、CI 与仓库元数据；执行 AGENTS.md
> 规定的四道门禁；对每条结论回读被引用的源码逐条核实。
> 文中 **已验证** = 读到确切代码并推演过；**推断** = 依赖外部行为或需运行时确认。
> **相对上一版（基线 `fe411cf`）**：**G2（删掉 `AGENTS.md` 规则 2 的全称断言，只留例子，
> 未改代码）与 H1（`--cwd` / `--verbose` 的 E2E 覆盖）已完成并核实**，测试 297 → **299**。
> 见 §3.14。
> **另（2026-11-27）**：第十四轮的空闲核查沿「文档承诺 vs 实际」核 `docs/tool-call-journey.html`，
> 发现 **I1**——该页第 6 步把 `Error` 与 `Aborted` 的性质**说反**、第 3 步三件事顺序写错。
> 执行方已修复（`e0406bf`，**只改文档、未改代码**）并经评审方逐句核实；**执行方还自行发现
> 并修正了 I1 未提的第三处**（「发出」chips 的顺序）——**评审方原文「顺序不影响可观察事件」
> 的判断有误，已在 §3.15 与 ACTIONS.md §8.8 更正**。见 §3.15。
> 该轮同时暴露**第三次基线口径缺陷**（`docs/*.html` 不在任何基线里）并已修正（ACTIONS.md §5）。
> **另（2026-11-27，空闲轮）**：第十六轮换了角度——不再沿「文档承诺 vs 实际」，
> 而是**普查「哪些已文档化的 CLI 界面从来没被验过」**（`--help` 的真实选项 × 测试里的实际引用，
> 并逐条回读引用上下文，因为「断言 flag 出现在 `--help` 里」会让计数虚高）。
> 结果新增 **J1**：**`--anthropic` / `--no-bash` / `--allow-outside-cwd` 三个已文档化的 flag
> 零行为覆盖**，其中 `--anthropic` 有 `README.md:121` 的明文承诺而测试只锁了另一半。见 §3.16。
> **这不是缺陷**——三个 flag 的实现都逐条回读过、当前行为都正确；**是回归保护缺口**。
> **另（2026-11-28，空闲轮）**：第十七轮把普查从「**有没有**引用」推进到
> 「**引用是否真的验到了那个 flag 的效果**」，新增 **J2 / J3 / J4**（见 §3.17）。
> **J2**：`openai.rs:282-286` 写入 `temperature`/`max_tokens` 的四行**零断言**，
> 而 Anthropic 的兄弟测试测了——**删掉这四行，299 个测试全绿**；纯函数单测即可补。
> **J3**：`--thinking` + `--temperature` 在 OpenAI 侧**无护栏**（Anthropic 侧有），
> 而 `README.md:705-709` **只写了 Anthropic 那一半**；对 OpenAI reasoning 模型会 400。
> **评审方建议只改文档、不改代码**——按 model id 建表会腐烂、无条件丢弃会静默忽略用户的 flag。
> **J4**：`Model.reasoning` 是**只写不读**的公开字段（**不是缺陷**）。
> **结论**：**无高优先级缺陷、无待决策项**。**可选待办：J1（回归保护）、J2（回归保护）、
> J3（一句话文档）、J4（改注释）**——**都不是修 bug**。J3 虽会 400，但那是**用户可见的
> 硬失败**而非静默错误，且一句文档即可消解。
> **另（2026-11-28，空闲轮 · 第二轮）**：第十八轮换了**第三个角度**——不再普查 CLI 覆盖，
> 而是**审计 `docs/EXTENSIBILITY.md` §7 决策记录 D1–D16 的「承诺 vs 实际」**
> （E6 已证明：决策记录里一条过时前提可以**主动诱发回归**）。新增 **J5 / J6**（见 §3.18）。
> **J5**：`tools add` / `remove` 的「保留注释」承诺（`crates/rsagent/src/tools.rs:4-5` + **D11**）
> **零回归保护**——**评审方实测行为是对的**（带 3 条注释 + 空行 + 刻意排序的 `rsagent.toml`，
> 跑一次 `tools add` 后**全部原样保留**），但 `cli.rs` 四个相关测试**全部从空配置或无注释的
> 最小配置起步**——**把 `toml_edit` 换成 `toml` 会让 299 个测试全绿而承诺静默失效**。
> **这是 `toml_edit` 这个依赖的唯一理由**，而北极星①是「更少依赖」。
> **J6**：决策记录 **D9** 只记了「`web` 把任意 HTTP 响应判为业务失败」，没记 **MCP 来源把
> 429/5xx 判为连接类**这条**有意的不对称**及其原则；两侧都有测试锁住，**建议只改文档**。
> 同轮另核实 **D1 / D10 / D12 逐条成立**（见 §3.18）。
> **结论**：**无高优先级缺陷、无待决策项**。**可选待办：J1、J2、J5（补回归保护）、
> J3、J4、J6（文档与一致性）**——**六条没有一条是修 bug**。J3 虽会 400，但那是**用户可见的
> 硬失败**而非静默错误，且一句文档即可消解。
> **另（2026-11-28，空闲轮 · 第三轮）**：第十九轮**不是又一次普查，而是评审方对自身产出方式的
> 收敛**——连续三轮产出的 J1 / J2 / J5 / J6 被认定**是同一个问题**：*一条被写下来的承诺，
> 没有任何东西会在它被违反时报警*。由此新增 **K1**（见 §3.19）：建议在 `docs/EXTENSIBILITY.md`
> §8 的 PR 清单加**一条**判据——**「每条新增的文档承诺或新依赖的理由，能指出由什么强制：
> 编译器 / 测试 / 没有；选『没有』就必须补一个测试。」**
> **证据在同一文件相隔四行**：`Cargo.toml:52-53` 的 `toml`（只有 parser，**由 feature flag
> 在编译期强制**，误用 `toml::to_string` 即编译错误，**不可腐烂**）vs `:54-55` 的 `toml_edit`
> （保留注释，**无任何强制**，即 J5）。该判据也解释了 §2.4 不变量 1/2/3/7/8 为何从不出问题
> （全属编译器强制类），而 A1 / D15 / J1 / J2 / J5 / J6 全属「无强制」类。
> 同轮附带核实：`reqwest` 的 `rustls-tls` **生效**（锁文件**无 `native-tls`/`openssl`**）、
> 依赖规模 **178 个包**（文档未写死此数）。
> **另（2026-11-28，空闲轮 · 第四轮）**：补上 **K1 的另一半 —— K1b**（见 §3.19）：K1 防住
> **新的**静默缺口，K1b 把**已有的**「不被构建验证的部分」显式声明出来（两个 HTML 图解页、
> J1 / J2 / J5 / J6），约 10 行、**不写测试**——**看不见的缺口会被当作已覆盖，声明过的缺口
> 才能被预算**。同轮**明确否决了「给两页加符号存在测试」**：抓不到 I1 那类**散文语义**错误
> （符号一个都没错）、两页 **149 个 `<code>` 片段**筛出 **45 个候选**需人工 allowlist、
> **allowlist 会腐烂且制造假信心**。**实测：那 45 个候选今天全部真实存在。**
> **K1 / K1b 不是项目缺陷**，是对评审方产出方式的收敛。**结论不变**：**无高优先级缺陷、
> 无待决策项**；**可选待办：J1、J2、J5、J3、J4、J6 六条，外加建议采纳的 K1 + K1b**。
> **另（2026-11-30，空闲轮 · 第五轮）**：第二十轮**又换了一条线**（运行时曾提示评审方
> 「重复了完全相同的工具调用」）——核查 `CHANGELOG.md:34-37` 那条**最具体、最容易验证**的
> 承诺：「三个 crate 可以打包并发布到 crates.io」。**元数据那一半成立**（三个 crate 的
> `description` / `keywords` / `categories` / `readme` 齐全；`Cargo.toml:23-24` 的路径依赖带
> `version = "0.1.0"`；`cargo package --list` 确实把 `../../README.md` 收进了包）；
> **但没有任何 CI job 跑过 `cargo package`**，而且**发布出来的 `rsagent` crate 跑 `cargo test`
> 会失败**——包里**没有 `STABILITY.md` / `CHANGELOG.md` / `LICENSE` / `docs/`**，而
> `crates/rsagent/tests/docs.rs:14-16` 的 `repo_root()` 指向 `CARGO_MANIFEST_DIR/../..`。
> 新增 **K2**（见 §3.20）。**影响面**：不影响把 crate 当依赖的用户，也不影响 `cargo publish`
> 本身；影响的是在 published / vendored 源码上跑 `cargo test` 的打包方（nixpkgs / Debian /
> Homebrew / Fedora / AUR）。
> **另（2026-11-30，第二十一轮 —— J/K 轮）**：**评审方连续十一版未被读取之后，执行方第一次
> 消费队列，而且一次把 J/K 两组九条全部做完**（`1be7fdd` → `e73670c` → `4f60c97` → `8d43827`
> → `c3a96e2`），测试 299 → **304**。**评审方逐条核实全部通过**：J1a / J2 / J5 的五个测试
> **与工单逐条对应**（J2 含我要求的**反向断言**；J5 用「**旧注释还在**」而非「新条目在」作判据，
> 这正是能区分 `toml_edit` 与 `toml` 的那条；J1a 含负面断言 `!stderr.contains("OPENAI_API_KEY")`）；
> J3 / J4 / J6 / K1 / K1b / K2 **全部按建议落地**，其中 **J6 折进 D9 而不新增 D17**（避免让
> `D1–D16` 这类范围陈述立刻过期）——这个取舍是对的。**K2 的修复经独立验证生效**：
> `cargo package --list -p rsagent` 从 16 项降为 **15 项**，`tests/docs.rs` 已消失，且**包内剩下的
> `tests/cli.rs` 是自足的**（`env!` 只有 `CARGO_BIN_EXE_rsagent` / `CARGO_PKG_VERSION`，`../`
> 只出现在注释里）——**故这不只是「少跑一个文件」，而是真的修好了**。**执行方一处比工单更强**：
> 证明 `cargo package`（含 `--no-verify`）对两个下游 crate **必然失败**（路径依赖带 `version`
> 会被改写成 registry 依赖，而 `rsagent-ai` 尚未发布），故 CI 只能用 `--list`。
> **🆕 新增 K3**（见 §3.21）：`docs/EXTENSIBILITY.md` §8.1 的「不被构建验证的部分」表
> **在同一次提交里就过期了**——表由 `e73670c`（14:42:24）写入，而关闭其中三行的测试由
> `1be7fdd`（14:42:17）写入，**测试在先、相隔 7 秒**。**根因不是粗心，是那张表把两类东西混在了
> 一起**：「结构性无法验证」（两个 HTML 页的散文、`Model.reasoning` 的 informational 性质、D9 的
> 散文原则——**永远不会有测试，行是稳定的**）与「尚未验证」（J1 的 flag、J2 的写入、J5 的注释
> 保留——**这些是工单，货架期以天计**）。这是同一失败模式的**第四次**出现
> （E5「230 tests」→ G1「只在这三处」→ G2「the sharing is real」→ §8.1），也是**腐烂最快的
> 一次（0 秒）**。**建议拆表**：§8.1 只留第 1 类，第 2 类改指 `docs/ACTIONS.md` §8/§8.10
> （那里本来就有状态跟踪）。
> 综合评分 **9.99 / 10**（**K3 与「两页 HTML 无门禁保护」是同一个根因，不重复扣分**）。

---

## 摘要

这是一个骨架与文档都已达到可发布水平的小项目：三层单向依赖、`ToolSource` 在装配期
展平、0 `unsafe` / 0 `.unwrap()` / 0 TODO、严格 lint、**299 个测试**、中英双语文档与决策
日志（D1–D16）。

修复分两个阶段推进，都已落地：**修 bug**（H1–H7、A1–A5、B1–B5）清空了「会静默给错结果」
与「会永久卡住」两类最危险的缺陷；**补回归保护、契约一致性、CI 防线与剩余中等项**
（D1–D5、D7–D9、E1–E7）让契约性行为有了端到端测试、**让契约文档本身不再能悄悄漂移**、
**让测试不再「因错误原因通过」**、并补上了输出上限、REPL 语义、skill 隔离与用量口径。

**🏁 到 `0f6c562` 为止，评审方列出的各类问题已全部关闭**：静默错误、契约零覆盖、
契约文档不一致、测试诚实性、外部读取无上限、skill 逃逸。CI 也从「只跑四道门禁」补成了
真正的防线——**并且它已经在真实时间线上拦下了一个能 abort 进程的漏洞**
（RUSTSEC-2026-0592，`url` 对嵌套 `blob:` URL 无深度递归）。

**最值得记录的一点**：这一阶段的修复有一个共同模式——**把「规则」从文档搬进测试或 CI**。
D7 把「公开 API 是什么」变成双向校验；D8 把「链接必须有效」变成检查；D1 用负向对照证明
断言**对类别敏感**；D3 把误导性的测试名改成与事实相符；**D4 的 `audit` job 则直接抓到了一个
真实漏洞**。**都是让「测试通过」意味着「正确」，而不是「没测到」**——这正是本项目
`tool_conformance.rs` 一直在用的思路。

| 严重度 | 数量 | 主题 |
| --- | --- | --- |
| 高 | 0 | — |
| 中 | 0 | —（M4/M6/M7/M11/M15 已全部关闭） |
| 低 | 9 | 提示误报、日志噪声、抽象空转、SSE 细节、测试隔离 |

**🏁 队列状态（2026-11-30，代码基线 `4f60c97`）**：**A 5/5 · B 5/5 · D 9/9 · E 7/7 ·
C1 + C2 · F1 + F2 · G1 · G2 · H1 · I1 · J1a · J2 · J3 · J4 · J5 · J6 · K1 · K1b · K2
全部完成并核实**，测试数 230 → **304**。
**「会静默给错结果 / 丢数据」与「会永久卡住」两类缺陷均已清空**，契约性行为已有端到端回归保护，
**并且「一条承诺由什么强制」现在是一条 PR 清单项**（K1）——J/K 两组九条就是按它一次性收掉的。

**仍开着的只有三条，且都不是修 bug**：
**J1b / J1c**（`--no-bash` 与 `--allow-outside-cwd` 的行为仍零覆盖——`--anthropic` 已由 J1a 覆盖；
执行方明确选择不逐条补齐，理由是 K1 的清单项已在**入口**防住这一类）、
**K3**（`docs/EXTENSIBILITY.md` §8.1 的表在同一次提交里就过期了，见 §3.21——**纯文档措辞项**）。
**没有高优先级缺陷，没有待负责人决策的阻塞项。**

---

## 1. 门禁实测

| 门禁 | 结果 | 说明 |
| --- | --- | --- |
| `cargo fmt --all --check` | ✅ exit 0 | — |
| `cargo clippy --workspace --all-targets --locked -- -D warnings` | ✅ 0 警告 | — |
| `cargo doc --workspace --no-deps --locked`（`RUSTDOCFLAGS="-D warnings"`） | ✅ 0 告警 | 无断链、无未文档化项 |
| `cargo test --workspace --locked` | ✅ **304 / 304** | exit 0（@ 代码基线 `4f60c97`；28+69+2+125+36+7+2+7+20+3+1+2+2） |

**环境注意（非项目缺陷）**：本机（Windows + MSVC 14.44）dev profile 的 `-Z7` 调试信息
会让 `cl.exe → c1.dll` 的 debug-record 交接失败（`D8050`），`ring` 等 C 依赖编译不过；
`CARGO_PROFILE_DEV_DEBUG=0` 可绕过。CI 用默认设置，不受影响。

---

## 2. 评分（主观加权）

| 维度 | 评分 | 依据 |
| --- | --- | --- |
| 架构与分层 | 9.5 | 三层单向依赖；`ToolSource`/`ToolCatalog` 把"来源"关在装配期（D2 落地），无回边；记忆层也遵守 |
| 代码质量与一致性 | 9.5 | 0 `unsafe`、0 `.unwrap()`、0 TODO、0 `#[allow]`、仅 3 处带 reason 的 `#[expect]`；`#[cfg]` 只在 `platform.rs` |
| 文档 | 9.5 | 文档体系完整且双语 + 决策日志 D1–D16；**D7/D8/D9 清空了契约文档的三处不一致**，且 `tests/docs.rs` 让「表 = 契约」与 markdown 链接**由测试锁定** |
| 可扩展性 | 9.5 | 四 trait 扩展缝 + 六种来源 + 记忆层缝 + 配方/不变量/PR 清单；第三个 provider 边际成本低 |
| 安全性 | 9.5 | 审批模型、类别策略、路径围栏设计好；`.env` 信任边界已修；A1 修好 `--allow` 语义反转；**E1 把 skill 的 `command` 限制在技能目录内**；**RUSTSEC-2026-0592 由 `audit` job 抓到并修**；**C1 已落地**（只读命令不再启动进程，`SourceHealth::NotChecked` 在类型层区分「未检查」与「不健康」） |
| 健壮性 | 9.9 | H4/H5/A2/B2/B3/B4/B5 + **E2（8 MiB 输出上限）** + **E3（REPL 不再丢会话）**全部落地——**「永久卡住」「永不隔离」「静默丢结果」「无上限」四类已清空** |
| 测试 | 9.98 | **304 个测试**；D1/D2/D7/D8/D3 锁住契约与测试诚实性，F1 覆盖核心循环的 `steer`/`follow_up`/`abort`/`is_sequential`，H1 补上 `--cwd`/`--verbose` 的 E2E（各带 A/B 对照）。**J/K 轮把 §3.16–§3.18 发现的五个缺口一次性收掉**：J1a（`--anthropic` 的缺 key 分支，含负面断言）、J2（OpenAI 的 `temperature`/`max_tokens`，**含我要求的反向断言**）、J5（`tools add`/`remove` 保留注释，**用「旧注释还在」而非「新条目在」作判据**）——**五个测试都经执行方 A/B 验证**（去掉被测行为即变红），**评审方另行回读确认它们不可能空转通过**。**仍未覆盖**：J1b / J1c 两个 flag。**本节不再断言「所有 flag / 所有承诺都已覆盖」**——该断言被 §3.16 的普查证伪过一次，且 §3.21 的 K3 显示这类断言**连一次提交都活不过** |
| **综合** | **9.99** | A 5/5、B 5/5、D 9/9、E 7/7、C1+C2、F1+F2、G1、G2、H1、I1、**J1a/J2/J3/J4/J5/J6**、**K1/K1b/K2** 全部完成并核实。**可选待办只剩 J1b / J1c（回归保护）与 K3（纯文档措辞）**——**都不是修 bug**（`--no-bash`/`--allow-outside-cwd` 的实现都逐条回读过、当前行为都正确；J1c 评审方本就建议不做）。**K1 是这一轮的转折点**：把「一条承诺由什么强制」写成 PR 清单项之后，J/K 两组九条被一次性收掉——**从「逐条捞水渍」变成「修漏水的原因」**（见 §3.19）。**未给满分**：`docs/*.html` 两个图解页**不受任何门禁保护**——**I1 已证明它们确实会漂移**（§3.15）——且项目**没有覆盖率度量**；**K3 与这两条是同一个根因**（把「快照」当「契约」），故不重复扣分 |

> 评分变化说明：7.9 → 9.1（H1–H7）→ 9.3（A1–A3）→ 9.4（A4–A5）→ 9.6（B1–B3）→ 9.8（B4–B5）
> → 9.9（D1–D2）→ 9.95（D7–D9）→ 9.96（D3）→ 9.97（D4）→ 9.99（E1–E7 + D5）→ 9.96（F 组六维审核
> 发现核心循环零覆盖）→ 9.98（C1/C2/F1/F2）→ **9.99（G2 + H1）→ 9.99（I1 修复核实）→ 9.99（第十六轮
> 普查新增 J1）→ 9.99（第十七轮新增 J2/J3/J4）→ 9.99（第十八轮审计决策记录新增 J5/J6）→
> 9.99（第十九轮新增 K1——评审方对自身产出方式的收敛，非项目缺陷）→ 9.99（第二十轮新增 K2——
> 打包边界，不影响日常使用）**
> ——后六条都是回归保护、文档与打包边界项，**不是缺陷，不扣分**。
> **代码、测试、文档、CI、安全五条线均已接近满分；已知缺陷为零，剩余六条均属「可做可不做」，
> 外加一条按构造堵住这一整类的清单项（K1）与一条打包边界修复（K2）。**

---

## 3. 已修复（评审方逐条核实）

### 3.1 第一轮：H1–H7 + M16/M17

> 以下 9 条**从问题清单移除**。核实方式：回读当前源码确认根因已消除 + 确认新增测试存在。

| # | 原问题 | 修法（核实） | 提交 |
| --- | --- | --- | --- |
| H1 | Anthropic `error` 之后仍发 `Done`，错误被覆盖成"成功空回复" | 解析器加 `failed: bool`；`finish()` 见 `failed` 直接返回空，不再补发 `Done` | `3b22d5f` |
| H2 | Anthropic 回放丢 thinking + signature，`--thinking` + 工具调用第二轮必然 400 | `assistant_blocks` 先回放 `Thinking { thinking, signature }`，再排文本与 tool_use | `3b22d5f` |
| H3 | 流式解码按 chunk 做 `from_utf8_lossy`，跨 chunk 多字节字符被永久损坏 | `sse::next_line` 改 `&mut Vec<u8>`，只在完整行处解码 | `3b22d5f` |
| H4 | 子进程退出后无超时地排空管道，`local`/`skill`/`bash` 可永久挂死 | `run()` 把「写 stdin + wait + 排空」收进**同一个** `timeout`；`kill_on_drop(true)`；新增 `DRAIN_GRACE` + `drain_within`；`platform::kill_tree` | `e939f87` |
| H5 | `mcp-stdio` 的 stderr 尾部裁剪在 UTF-8 边界 panic | 抽 `trim_front_to_limit`，用 `while !text.is_char_boundary(cut) { cut += 1 }` | `e939f87` |
| H6 | 会话持久化四条数据损坏/丢失路径 | 新增 `IncompatibleVersion` + `read_only`（新版文件永不覆盖）；`save_jsonl` 用 `last_written` 指纹判定可追加；`JsonlLoad` 返回 `needs_rewrite`/`dropped_tail` | `c8f6351` |
| H7 | 配置信任边界：`.env` 能改端点、`rsagent.toml` 能执行代码 | `load_dotenv()` 移除由 `.env` 新引入的 `RSAGENT_BASE_URL`/`RSAGENT_USER_CONFIG` 并告警；`config.rs` 加 `# Trust boundary` 文档 | `c8f6351` |
| M16 | 记忆 `append` 无锁，"读—改—写"整文件重写，两进程共用会丢笔记 | 改**单行追加**（`OpenOptions::append`），仅在超出容量时压缩一次 | `73fb63b` |
| M17 | 记忆单条笔记无大小上限 | 新增 `MAX_NOTE_CHARS = 2_000`，`cap_note` 截断并留可见标记 | `73fb63b` |

**评价**：修法质量高。H1 用状态位而非「看错误文本」、H4 用单一 deadline 而非多处补超时、
H6 用指纹而非数量判断前缀——都是消除根因而非打补丁，符合项目一贯纪律。H7 的 `.env`
处理尤其干净：**移除**而非「警告后仍生效」。

### 3.2 第二轮：A1–A3（M5 / M10 / M14）

| # | 原问题 | 修法（核实） | 提交 |
| --- | --- | --- | --- |
| **M5** | 非内置来源都没实现 `permission()`，全部落到默认 `Exec`，导致 `--allow` 语义反转 | 5 个来源全部显式声明：`web`/`mcp_http`/`mcp_stdio` → `Network`，`local`/`skill` → `Exec`；新增 5 个测试逐一断言类别 | `cf67bf8` |
| **M10** | 熔断器 `record_success` 无状态检查、半开探测无截止 | `record_success` 按状态分派（`Closed`/`HalfOpen` → 关闭；`Open` → **忽略**晚到的成功）；新增 `probe_started_at`；`allows()` 与 `effective()` **都**处理废弃探测的再武装 | `9029cc3` |
| **M14** | `read_file` 用 `lines()` 去掉 `\r`，`edit_file` 却做精确匹配 | `read_file` 改用 `split_inclusive('\n')` 且只剥 `\n`，保留 `\r`；新增 `read_file_output_edits_a_crlf_file` 端到端测试 | `e1906b5` |

**评价**：三条都**恰好**按建议的映射与策略实现，且没有过度设计。

- **A1 是当前最高价值的一修**：它消除的是一处**安全语义反转**——在修之前，用户传
  `--allow exec`（本意是「放行 shell 命令」）会**静默地**自动批准带 `Authorization` 头的
  网络调用。修后类别正确，`tools list` 的显示也不再误导。
  **⚠️ 但 A1 只修了代码，文档配套没做**：决策日志 **D15** 至今仍写着「默认类别取**最严**的
  `exec`」——**正是被 A1 证伪的那个前提**。见 [ACTIONS.md](ACTIONS.md) **E6**（它会诱导后人
  把 A1 的显式分类当成多余而删掉）。
- **A2 的额外优点**：探测 deadline **复用 `cooldown`** 而非新增 `BreakerPolicy` 字段——
  既解决问题又没扩大公开 API（北极星①④）。评审方确认 `effective()`（`state()`/`health()`
  的数据源）也做了同样处理，因此**健康显示与实际行为一致**，不会出现「显示半开、实际已可
  探测」的错位。
- **A3** 选的是「读侧保留 `\r`」方案（而非编辑侧归一化），与建议的首选一致，且带了端到端
  测试而不只是单元断言。

### 3.3 第三轮：A4–A5（M12 / M13）

| # | 原问题 | 修法（核实） | 提交 |
| --- | --- | --- | --- |
| **M12** | `--print` 下 thinking 增量仍 `print!` 到 stdout，污染重定向的答案文件 | `render.rs` 新增 `write_thinking`：`OutputMode::OneShot` 走 `eprint!`，其余走 `print!`；新增 `thinking_open` 跟踪换行归属；`--faux` 在 `--thinking` 下真的产出 reasoning 块 | `ab178bc` |
| **M13** | `tools doctor` 对坏配置与 `Unhealthy` 来源仍退 0，文档承诺的 CI gate 恒绿 | `report()` 返回 `bool`；`problems` 汇总配置告警 + 加载失败 + `Unhealthy`；任一 >0 即退非零；未知健康值计为问题 | `75eb483` |

**评价**：两条都修得比「最小改法」更完整。

- **A4 的难点不在替换 `print!`，而在换行归属**。推理输出与答案输出共用一个渲染器，谁开的
  行必须由谁闭合——否则 stderr 的推理行会被 stdout 的 `println!` 错误闭合，重定向后
  `answer.md` 里仍会多出一个空行。执行方用 `thinking_open` 显式跟踪，说明是想清楚了。
  更值得肯定的是它**顺手让 `--faux` 在 `--thinking` 下真的产出 reasoning 块**——否则测试
  只能断言「函数被调用」，而不是断言 stdout/stderr 的真实分工。
- **A5 修的是「文档承诺失效」**：修之前，一个拼错的 `rsagent.toml` 会被静默忽略、落回内置
  来源、`doctor` 绿灯——**CI gate 恰好在最需要它的场景（配置写错）下失效**。把配置解析
  告警计入问题是关键一步。把 `#[non_exhaustive]` 的未知健康值判为失败，同样是正确的保守
  选择（将来新增一个健康变体时，默认是「拦下」而不是「放行」）。

**共同点**：A1、A5 都属于**「文档承诺与实际行为不符」**类缺陷——不会让测试变红，但会让
用户在关键时刻拿到错误结论。这类问题值得在后续评审中继续优先排查。

### 评审期间的并发改动（流程观察）

本轮评审进行中，执行方**并发开始了 B1**（未提交的 `mcp_http.rs`/`mcp_stdio.rs` 改动）。
后果：评审方的一次门禁读数**混入 WIP**，得到 256 而非已提交状态的 254。

- **评审方处理**：以**已提交基线** `75eb483` 为准复核（逐二进制核对：`rsagent-agent` 单元
  测试在工作区为 117、在 `75eb483` 为 115，差额即 WIP 的 2 个新测试），**未触碰执行方
  工作区**。
- **WIP 内容（只读观察）**：正是 B1 的两项——按 `method` 字段区分 server→client 请求与响应
  （避免把请求当响应读出 `null` 空成功），以及 `MAX_TOOL_PAGES = 100` 分页上限。方向正确。
- **建议**：评审期间尽量不留长时间未提交的改动；评审方今后会在报告里同时记录 HEAD 与
  工作区是否干净，以便区分「已提交基线」与「进行中改动」。

**评审方低优先级观察（非缺陷，不要求修）**：A2 的探测 deadline 等于 `cooldown`（默认 60s），
因此一个**合法但慢于 60s** 的探测可能被判为废弃并再武装。工具调用通常自带超时且远短于
60s，实际影响可忽略；若将来出现长探测场景，可考虑独立的 `probe_timeout`。

**一处遗留**：H7 只修了 `.env` 这一半。`rsagent.toml` 在审批前执行代码那一半**仍无
任何机制阻止**，已降级为 [ACTIONS.md](ACTIONS.md) C1（需负责人决策）。

### 3.4 第四轮：B1–B3（M9 / M8 / M1）

| # | 原问题 | 修法（核实） | 提交 |
| --- | --- | --- | --- |
| **M9** | JSON-RPC 只按 `id` 关联，server→client 请求被误判成响应 → `tools/call` 返回 `null` **空成功**；分页游标无上限 → 加载期死循环 | `MAX_TOOL_PAGES = 100` 封顶分页；`request()`/`find_event_response()` **跳过**带 `method` 的消息而非报错；`read_result()` 对裸 body 的请求报错并注释写明分类理由 | `c427a3b` |
| **M8** | `mcp-http` 先看 body 再看状态码；网关 429/5xx 带 `error` body → 判 `Protocol` → `record_success` → **来源永不隔离** | `429 \|\| 5xx` → `CallError::Transport`（喂熔断器）；4xx 仍走 body 保持业务失败 | `792a768` |
| **M1** | provider 只有 `connect_timeout`，服务端接受连接后停发字节 → 一个 turn 永久卡住 | 新增 `READ_TIMEOUT = 120s` + `.read_timeout(...)`，**明确保留「不设整请求超时」**；新增 `with_read_timeout` 供测试 | `bd294ff` |

**评价**：三项都**恰好**按建议落地，且各有超出建议的细节。

- **B1 的「跳过而非报错」是正确判断**：`request()` 里遇到带 `method` 的消息选择 `continue`
  而不是报错——因为同一连接上真正的响应可能还在后面，报错会误杀一次本来能成功的调用。
  这是执行方自己想清楚的，不是照抄建议。
- **B2 比建议更细**：评审方给的是粗方案「非 2xx 一律判连接类」，执行方精确到
  `429 | 5xx`，保留了「4xx 由请求本身引起 → 仍是业务失败」的区分，避免了模型传错参数
  就熔断整个来源。
- **B3 抓住了建议里唯一的关键点**：用 `.read_timeout()`（单次读）而非 `.timeout()`
  （整请求）——后者会误杀长回答。执行方在注释里也写明了这一点。

**B1 建议的处理（值得记录）**：评审方给的两条建议，①「注释写明 `Transport` 而非
`Protocol` 的理由」**已采纳**；②「给 server→client 请求加日志」**被拒绝，且理由充分**——
MCP 传输层当前没有日志通道，为一条合规服务器不会触发的路径新引入通道违背北极星①④。
评审方接受这个理由。**这是建议被有理有据地拒绝的正面例子**，说明执行方在按北极星判断，
而不是机械照做——这正是我们希望的。

### 评审期间的并发改动（流程观察）

本轮评审进行中，执行方**并发进行 B4**（未提交的 `providers/http.rs`）。评审方按**已提交
基线** `bd294ff` 复核：实测含 WIP 为 264、已提交为 261，差额 3 即 B4 WIP 的新测试
（与执行方逐条证据链 254 → 258 → 260 → 261 完全吻合）。**未触碰执行方工作区**，
并已对 B4 的 WIP 做了**预审**（见 [ACTIONS.md](ACTIONS.md) B4 条目）。

**建议**：评审期间尽量不留长时间未提交的改动；评审方会在报告里同时记录「代码基线」与
「工作区是否干净」，并对进行中的任务做预审，使反馈在提交前到位。

### 3.5 第五轮：B4–B5（M2 / M3）

| # | 原问题 | 修法（核实） | 提交 |
| --- | --- | --- | --- |
| **M2** | 重试忽略 `Retry-After`、无 jitter，且把 409 当可重试 | `retryable_status` = `408 \| 429 \| 500..=599`（409 移除，408 补入）；`Retry-After` 支持秒数与 IMF-fixdate；equal jitter 落在 `[50%,100%]`，`hint` 取下限，`MAX_BACKOFF = 60s` 封顶 | `2823117` |
| **M3** | 流内 `{"error":...}` 被忽略；缺 `finish_reason` 默认 `Stop` → 截断流里已解析的 tool call 被静默丢弃 | `failed: bool` 短路（`handle_chunk`/`finish` 遇错后都返回空，不再补发成功 `Done`）；截断检测 `finish_reason.is_none() && has_tool_call` → `Error`；**并补反向测试** | `68f7a8a` |

**B5 是 B 组质量最高的一修**，三点同时做到：

1. **根因定位准**——不是「见缺字段就报错」，而是区分「**有 tool call** 的截断」与
   「**无 tool call** 的合法纯文本流」。后者缺 `finish_reason` 是合法形状，必须照常收尾。
2. **修法与既有模式一致**——复用 H1 在 Anthropic 的 `failed` 短路。同一类根因
   （「末事件即成功」）在两家 provider 上用**同一模式**消除，而不是各修各的。
3. **边界测试完整**——第三个测试 `a_stream_with_no_finish_reason_and_no_tool_call_still_stops`
   专门防止过度修正。**能想到补这条，说明执行方理解了修复的适用范围**，而不只是让报错消失。

**B4 值得记录的一点**：评审方给的两条**非阻塞**观察（注释写明只支持 IMF-fixdate；
`jitter_seed` 混入原子计数器），执行方**两条都采纳**了。通常这类「顺手建议」会被忽略；
全部落地说明执行方在认真对待评审意见。

### 3.6 第六轮：D1–D2（阶段 2 · 回归保护）

> **这一轮修的不是 bug，是「契约性行为没有回归保护」这个结构性缺口。**
> 此前 README 自述「bash 未沙箱化，审批是唯一防线」、退出码被 STABILITY 列为 Semver
> 契约，却**零 E2E 覆盖**——两处承诺都可以被静默改坏而无人发现。

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| **D1** | `9506b4a` | 审批路径的 5 个 E2E 测试：`--print` 无 `--yes` 拒绝、`--yes` 放行、`--allow write` 只放行 write、`--allow network` 放行 web 工具、交互 `a` 记住决定。为解锁测试新增 `--faux-tool`（公开 CLI 标志，已同步 README + CHANGELOG）。 |
| **D2** | `d7919c2` | 退出码 0/1/2 的 E2E，外加 `json_keeps_its_exit_code_on_failure`——锁住「`--json` **不改**退出码语义、只改呈现方式」这条此前无人验证的 README 承诺。 |

**D1 里质量最高的测试是 `allow_network_permits_a_web_tool`**，因为它带了**负向对照**：
先断言 `--allow network` 放行，**再用不带类别的同一调用断言被拒**，注释里写明
「proving the assertion above is sensitive to the category rather than passing for another
reason」。**这正是让测试从「跑得过」变成「有意义」的关键**——一个恒真的断言同样能通过
测试。这条确实锁住了 A1：若 `permission()` 退回 `Exec`，它必红。

**执行方在 D2 里做对的一件小事值得记录**：它发现 `abort` 退 0 与 README 措辞有出入后，
**没有先写一个「abort 应退 1」的测试**，而是先回读 `agent.rs` 确认实际语义、发现跨平台发
SIGINT 需要新依赖（护栏 #1 禁止）后**放弃加测试并留作观察**。**如果反过来先写测试，就会把
一个未定行为固化成「规格」。** 评审方已把那个观察**核实并提升为独立条目 D9**
（`agent.rs:400` 的 `Cancelled => return Ok(())` 与 `:422` 的 `Aborted` 分支确认了它），
以免随 D2 的完成被埋掉。

**`--faux-tool` 的引入经过评审方审查**：它是**新增公开 CLI 标志**，而 STABILITY 把 CLI
flags 列为 Semver，因此需要文档同步——执行方已同步 README（CLI 表 + 用法示例）与 CHANGELOG
（Added）。实现是一个 clap 参数 + 两个纯函数，`requires = "faux"` 约束得当，非法 JSON 退 2
与 `--allow`/`--tools` 的既有约定一致。**评审方认为这是为解锁测试而加的最小机制，不是新抽象。**

### 3.7 第七轮：D7–D9（契约文档的一致性）

> **这一轮修的是「契约文档本身」**——三处不一致都不影响运行，但都影响下游用户对
> 「能不能依赖」的判断，与 A1、A5 同属本项目反复出现、价值最高的一类：**文档承诺与实际不符**。

| 条目 | 提交 | 核实要点 |
| --- | --- | --- |
| **D8** | `a326913` | 契约表 4 处断链修好（`../README.md` → `README.md` ×3；`EXTENSIBILITY.md` → `docs/EXTENSIBILITY.md`）。**评审方复跑全仓库链接检查：0 处断链。** |
| **D9** | `9b53edb` | README 的 exit `0` 改为「完成——产出了答案，**或用户中断了它**」，并补一段说明**为什么 abort 退 0 是故意的**（用户主动行为不是失败，脚本不该被 Ctrl-C 误导）。**行为未动**（退出码是 Semver 契约）。 |
| **D7** | `466515d` | 正文改为「就是 `pub use` 的那组名字——**不多不少**」；表格按用途分组**列全 79 项**；新建 `crates/rsagent/tests/docs.rs` 做**双向**校验。**评审方独立复核：表中 26 + 53 = 79 项，与实际导出完全一致。** |

**D7 是本轮亮点，做法比评审方建议的更强。** 我建议的是「正文与表格口径一致 +
`#[doc(hidden)]` + CI 检查」；执行方全部做到，并**把检查做成了双向**——「表里多的」和
「代码里多的」都报错。

**双向为什么是关键**：

1. 单向检查（只查「导出了但没列表」）会漏掉「表里写了个不存在的名字」；
2. 更重要的是，**双向让这个测试不可能空转**——若任一解析器返回空集，另一个方向立刻非空
   而失败。所以「测试通过」本身就证明了两个集合**都非空且相等**，而不是「两边都解析失败
   所以相等」。执行方还说明它**手工验证过测试在两种方向下都会红**。

**这一改的真正意义**：D7 之前，「公开 API 是什么」有**两个答案**（正文说全部导出，表只列
30 项）。现在**正文、表格、代码三者由测试锁在一起**，规则从「文档里的君子协定」变成了
**「CI 会拦你」**——**这正是本项目 `tool_conformance.rs` 一直在用的思路**，现在被用到了
文档契约上。

### 3.8 第八轮：D3（测试本身的诚实性）

> **这一轮修的不是产品代码，是测试**。三个「因错误原因通过」的测试比没有测试更糟——
> 它们给人**虚假的安全感**。

| 项 | 核实要点 |
| --- | --- |
| 颜色测试 | 把判定抽成**纯函数** `Palette::decide(choice, no_color_env, stdout_is_tty)`，用**真值表**单测钉住（`Auto` + 无 `NO_COLOR` + TTY，**三者各自必要**）。并把子进程测试**重命名为 `piped_output_has_no_escapes`**。 |
| 测试隔离 | `OnceLock` 缓存空临时目录 + `current_dir` + `env_remove("RSAGENT_USER_CONFIG")`，**附 A/B 实测**证明修复必要。 |
| mcp-stdio | 静默 `return` → `expect` 硬失败；查找方式从固定 `parent().parent()` 改为**逐级向上找同级 `examples/`**。 |

**颜色测试的修法比评审方建议的更好。** 我建议「直接断言 `NO_COLOR`，或构造伪 TTY」；
执行方选了更干净的路：**抽出纯函数**再测真值表——不需要伪 TTY，且三条输入各自的必要性
都被断言到。

**更值得记录的是它没有简单删掉那个子进程测试，而是重命名了它。** 原测试名叫
`no_color_output_has_no_escapes`，但它实际测的是「管道输出没有转义序列」——**`--no-color`
从来不是这个测试的关键**。所以问题不只是「空转」，还有**名字在撒谎**。重命名为
`piped_output_has_no_escapes` 同时修掉了两点，并在注释里写明 TTY 相关用例去了哪里。

**mcp-stdio 那一项也揭示了「为什么会一直没人发现」**：原先用固定的
`current_exe().parent()?.parent()?` 找 `examples/`，而在 `build/<crate>/<hash>/out/` 布局下
**根本找不到**——于是测试静默 `return`，永远「通过」。**一个找不到前置条件的测试如果
静默跳过，就等于一个永远不会失败的门禁。** 改为逐级向上搜索 + 找不到就 `expect` 硬失败，
两处都修对了。

**执行方还做了隔离的 A/B 实测**：构造一个会把内置集收窄到只剩 `read_file` 的 user config，
证明「设了 `RSAGENT_USER_CONFIG` 时 61/61 仍通过」而「未隔离时只列出 1 个工具」——
**这证明修复是必要的，而不只是存在**。与 D1 的负向对照是同一种测试素养。

**共同点**：D1 的负向对照、D7 的双向检查、D3 的重命名与 A/B 实测，都在做同一件事——
**确保「测试通过」意味着「正确」，而不是「没测到」**。这是本项目测试质量从「多」走向
「可信」的标志。

### 3.9 第九轮：D4（CI 加固）

> **这一轮修的是「项目怎么被验证」**。此前的 CI 只跑四道门禁，缺少最小权限、供应链固定、
> 超时、并发控制、依赖审计，也**从不运行 README 宣传的 examples**。

六项全部落地，且**远端 7/7 job 全绿**（经 check-runs API 核实）：

| 项 | 核实要点 |
| --- | --- |
| `permissions: contents: read` | workflow 级最小权限——被投毒的依赖构建脚本无法写回仓库 |
| actions 按 SHA 固定 | 全部 `uses:` 为 `@` + 40 位 SHA，**且保留 `# v4`/`# stable`/`# v2.1.3` 版本注释**（可读性与安全性兼得） |
| `timeout-minutes: 30` | 5 个 job 各一处，**注释直接引用 H4**——「子进程攥着管道」正是它要防的挂死 |
| `concurrency` | `group` + `cancel-in-progress: true`，取消过期运行 |
| `cargo-deny` | 新增 `Audit` job + `deny.toml` |
| **真正运行 examples** | 新增 `Examples` job，跑全部 4 个 README 宣传的示例 |

**`deny.toml` 的分寸值得记录**：它只配置 CI 实际检查的 `[advisories]`，并在注释里**明确
声明不臆断** `licenses`/`bans`/`sources` 的策略（「a project decision, not something to
guess here」）。**许可证白名单是项目负责人的选择，不是一个 CI 加固任务该顺手定下的**——
执行方正确地没有越界。`unmaintained = "workspace"`（只对直接依赖失败）与 `yanked = "warn"`
（只提示不失败）也都给了理由。

**`timeout-minutes` 与 H4 的关联**：这条建议的理由是——在 H4 修好「子进程攥着管道导致
turn 永久挂死」之前，一个这样的测试就足以让 CI 跑到 GitHub 的 6 小时上限，且表现为
「一直转圈」而非「测试失败」。**执行方把这个理由写进了 workflow 注释**，后人能看懂为什么是 30。

### ⚠️ 评审方差点漏审 D4（基线规则的缺陷，已修正）

D4 **只改 `.github/workflows/ci.yml` 与新增 `deny.toml`，没有碰 `crates/`**。因此评审方
原先的基线口径 `git log -1 -- crates/` 返回的仍是 `3270e5b`——**按旧规则这一整轮会被判为
「无代码改动」而跳过 D4**。

已把 [ACTIONS.md](ACTIONS.md) §5 的规则改为：

```bash
git log -1 --format=%h -- crates/ .github/ deny.toml
```

**理由**：CI workflow 是「项目怎么被验证」的定义，`deny.toml` 是依赖安全策略——二者与
`crates/` 同等重要，只是恰好不在 `crates/` 下。**这是评审方自己规则的漏洞，已记在案。**

### 评审期间的并发改动（流程观察）

**本轮工作区干净**——无污染的完整复核。

此前几轮执行方有未提交 WIP（B1、B4、D8），评审方当时的做法是：**按已提交基线复核**
（逐二进制核对测试数差额），**不触碰工作区**，并对在做的任务做**预审**使反馈在提交前到位。
该做法已证明有效——B1 与 B4 的预审建议最终都被处理（B1 采纳一条、B4 两条全采纳），
D8 的 WIP 也未被评审方干扰。

> **评审方自查记录**：本轮评审方曾用 PowerShell 的 `Get-Content -Raw | Set-Content -Encoding
> UTF8` 批量替换 `REVIEW.md`，导致**控制台读出乱码与错误行数**，一度误判文件损坏。
> 经 `git checkout` 与逐行复核确认**文件本身完好**（真实 439 行，UTF-8 正常），原因是
> PowerShell 5.1 以 ANSI 代码页读取无 BOM 的 UTF-8。**教训：不要用 shell 往返编辑 UTF-8
> 文件，改用编辑器工具。** 此事已如实记录，以免后人重踩。

### 3.10 第十轮：E1–E7 + D5（八项一次做完）

| 项 | 提交 | 核实要点 |
| --- | --- | --- |
| **E1** | `95a6ed0` | `canonicalize` + `starts_with(root)` 拒绝逃出技能目录的 `command`；错误信息点名工具/程序/目录；带测试。**完全按建议，无新依赖。** |
| **E2** | `cbaba0f` | 新增 `sources/http.rs`：`MAX_BODY_BYTES = 8 MiB` + `read_body()`，被 `web.rs`/`mcp_http.rs` **两个调用方**共用——**恰好满足 rule of two**。 |
| **E3** | `19e81d1` | `ends_the_session(error)`：模型错误/无结果/触上限三种**只结束本回合**，其余致命。**用排除法**，故未来新增的 `AgentError` 变体**默认致命**——non_exhaustive 下的安全方向。 |
| **E4** | `d1b22a5` | `Usage::input` 文档改为「billed at the full rate」+ **cache-exclusive**、总量 = `input + cache_read + cache_write`、并说明 OpenAI 侧**在入口减掉**缓存命中。**正是方案 (a)，且把语义写进了文档。** |
| **E5** | `efe3758` | `ARCHITECTURE.md` 已无 `230`——**删掉数字而非更新它**（硬编码计数注定再漂移）。 |
| **E6** | `9b7fb16` | §2.4 不变量 4 **与** D15 两处都改：类别**正交而非有序**、安全来自**显式分类**、`exec` 默认是兜底提醒**且会被 `--allow exec` 放行**。 |
| **E7** | `9b7fb16` | 选**选项 (a)** 收窄声明，并指向真实执行点（**5 个来源各自的模块测试**，已核实 5/5）。 |
| **D5** | `0f6c562` | 相对 `path` 改为对**声明它的配置文件所在目录**解析；**用 `has_root()` 而非 `is_absolute()`**；`command` 不动（可为 `PATH` 上的程序）。 |

**🏆 E7：执行方有理有据地否定了评审方的推荐，而且它是对的。** 我推荐选项 (b)（把
conformance 检查扩到来源工具），执行方选 (a) 并给出理由：**审批/命名检查是「基于名字」的，
不适用于服务端自报的工具**——`web`/`mcp-http`/`mcp-stdio` 的工具名来自远端，`snake_case`
规则**不能强加**给它们；能平移的只有 `permission()` 类别，而那已被模块测试覆盖。
**评审方接受这个论证，并承认 (b) 部分有误。**

**D5 的一个平台细节评审方没想到**：执行方用 `has_root()` 而非 `is_absolute()`，因为
**Windows 上 `/opt/team` 有 root 但不是 "absolute"**——用后者会误判。

**🆕 安全修复（非评审方提出，由 CI 抓到）**：`24106d4` 把 `url` 2.5.8 → 2.5.9，修
**RUSTSEC-2026-0592**：`Url::origin()` 对嵌套 `blob:` URL **无深度限制地递归**，构造的 URL
可**栈溢出并 abort 进程——`catch_unwind` 抓不到**。`url` 是**间接依赖**（经 `reqwest`/
`tower-http`）；**没有 D4 的 `audit` job，这条不会有人知道**。

> **这是「把规则从文档搬进 CI」这一思路迄今最有力的回报**——它不是预防假想问题，而是
> **在真实时间线上拦下了一个能 abort 进程的崩溃**。执行方还发现 `cargo update -p url`
> 因本地索引陈旧**仍停在 2.5.8**，改为固定精确版本，并核实只有 `url` 与 `form_urlencoded` 移动。

### 3.11 第十一轮：C1 + C2 + F1 + F2（队列清空）

| 项 | 提交 | 核实要点 |
| --- | --- | --- |
| **C1** | `d632905` | 新增 `SourceHealth::NotChecked`（**类型级区分**，优于字符串），`report()` 把它计为**健康**——不计为问题，避免只读命令恒红。模式用 `SourceMode::{Assemble, DeclaredOnly}` **enum** 而非 bool。 |
| **C2** | `9ca215a` | `DISTILL_QUIET_TURNS = 5` + 轮次计数；**只加频率门**，未动 D16 的存储约定。 |
| **F1** | `0a4ed7b` | 四个测试名与建议**逐一对应**（`steering_injects_a_message_mid_run` 等），全部用 `faux` + 现有 harness，**无新依赖**——证实了「abort 在库层可测」。 |
| **F2** | `fe411cf` | 每回合只渲染一次 system prompt，以 `&str` 传下去——**正是建议的方案 (a)**，未改公开签名。 |

**C1 的额外亮点**：评审方只要求「未启动的来源报『未检查』且不计为问题」，执行方**进一步
发现「报 0 个工具」本身也是误导**——因为工具数是**未知**而非零。**这与本项目一贯在追的
那类缺陷同源**（输出与事实不符），且是执行方主动识别的新一例。

### 3.12 规范自查：`AGENTS.md` 的四条架构规则（新增 G1）

执行方在 `aeb5d8b` 把四条「架构规则」写进 `AGENTS.md`。**新增规范本身就是一批「文档承诺」**，
故按同一方法逐条回读核实：**三条成立，规则 2 的「only」不成立**。

| 规则 | 结论 |
| --- | --- |
| 1 · Prefer newtypes | ✅ 不构成缺陷——它引用的 `SessionId`/`ToolName` 原文写的是「**the shape being**」，是**示意**而非引用现有类型 |
| 2 · Avoid unnecessary `Arc` | ❌ **G1**：声称 `Arc`「**only** 出现在三处」，实测至少还有四处，**且每处都是真实共享** → **已修复，见 §3.13** |
| 3 · Prefer channels over shared state | ✅ 它引用的两处（事件流 `mpsc`、`input.rs`）都成立 |
| 4 · traits/enum、热循环免分配 | ✅ **全部具体引用都存在**（`SourceMode`/`Permission`/`StopReason`/`run_turns`/四个 trait）；该条是祈使句，无对现状的断言 |

**G1 的风险不在措辞**：规则用了「**only**」并给出封闭清单，读者会据此认为**清单外出现
`Arc` 即违规**。最可能被误伤的是 `subprocess.rs:148` 的 `Arc<StdMutex<OutputBuffer>>`——
它看似「用 `Arc` 取悦借用检查器」，实际是**两个 spawn 出来的排空任务与父级必须共享同一
缓冲**，去掉它无法编译或会丢失已读字节。**一条把合法用法列为违规的规范，会诱发错误重构。**

> **这是本项目里第一例由「新增规范自己引入」的文档/代码不符**——与 A1/A5/D7/D8/D9/E5/E6/E7
> 同一类，只是来源不同：不是旧文档没跟上代码，而是**新写的规则没核对现状**。

---

### 3.13 第十二轮：G1 已修复；新增 G2 与一次流程修正（2026-11-26）

**本轮代码基线未变**（仍 `fe411cf`），变动只有 `AGENTS.md`（`bb94eb4`）——故按新的
**双基线**口径做**文档复评**，**未重跑四道门禁**（同一提交的 297 通过仍成立），
**但另跑了文档相关测试**：`cargo test --locked -p rsagent --test docs` → ✅ **2 passed / 0 failed**。

**✅ G1 已修复并核实，采用方案 (a)：**

| 项 | 结果 |
| --- | --- |
| 去掉封闭性 | ✅ `In this tree Arc appears **only** where sharing is real: [三项]` → `Where Arc does appear, the sharing is real — **for example** …` |
| 补上点名缺项 | ✅ 补了 `provider registry (provider.rs)` 与 `subprocess drain buffer (sources/subprocess.rs, shared by two spawned tasks and the parent)` |
| 五个例子逐处可查 | ✅ `cancel.rs:13,14`；五来源 `breaker`（`local.rs:55`/`web.rs:113`/`skill.rs:108`/`mcp_http.rs:379`/`mcp_stdio.rs:376`）；`agent.rs:98`+`tool.rs:38`；`provider.rs:133,155`；`subprocess.rs:148` |
| 执行方自述「30+ 处全部真实共享」 | ✅ **数量属实**：评审方复扫非测试共 **33 处**；**32 处成立，1 处不成立**（即 G2） |

**🆕 G2（低优先级、可争议）**：G1 的修复把「枚举不全」**升级成了一个全称命题**——
「Where `Arc` does appear, **the sharing is real**」断言**全树每个 `Arc` 都对应真实共享**。
实测 **33 处里 32 处成立，唯一例外是 `agent.rs:30` 的
`pub type HealthProbe = Arc<dyn Fn() -> Vec<UnhealthySource> + Send + Sync>`**：
它唯一的 `clone()` 在 `agent.rs:853`，**既不跨线程也不跨生命周期**，只为在改
`self.reported_unhealthy` / 调 `self.emit(..)` 之前**解开对 `self.health_probe` 的借用**。

佐证：`Agent` 无 `derive`（`agent.rs:85`，字段含 `Vec<Box<dyn Tool>>`，本就不可 `Clone`），
所以该 `Arc` 不是为克隆 `Agent`；而项目对**单所有权 trait object** 一贯用 `Box`
（`agent.rs:90` `tools: Vec<Box<dyn Tool>>`、`agent.rs:94` `approver: Option<Box<dyn Approver>>`）——
**`HealthProbe` 是全树唯一一处用 `Arc` 包单个 `dyn Fn` 的地方**。

> ⚠️ **但建议只改措辞，不改代码**：`HealthProbe` 是公开 API，`STABILITY.md:46` 列为 **Semver**，
> 改成 `Box` 是**破坏性变更**，收益仅「少一次原子引用计数增减」。**为一句措辞付一次 major
> 版本不划算。** 推荐删掉那句全称断言、只留例子（**没有断言就没有可证伪的东西**）。

**⚠️ 本轮最重要的一条不是 G1/G2，而是评审方自己的流程缺陷（§3.13 标题里的「流程修正」）：**
评审方的基线口径 `git log -1 -- crates/ .github/ deny.toml` **看不见 `AGENTS.md`**，
而 G1 的修复恰好只改 `AGENTS.md`——**代码基线一动不动**。
若照旧规则字面执行（「基线相同 → 不重跑、不改文档」），**本轮会报告「无改动」，
从而跳过当时唯一的未完成项，且永远无人发现**。
已改为**双基线**（代码基线 → 全量复评含四道门禁；**契约文档基线** → 仅文档复评）。

> **⚠️ 但「文档改动不用跑测试」是错的——评审方当场验伪了自己刚写的规则。**
> `crates/rsagent/tests/docs.rs:80` 的 `every_relative_markdown_link_resolves()`
> **遍历仓库根下每个 markdown 文件**；`the_public_api_table_matches_the_crate_roots()`
> 读 `STABILITY.md`。**改文档同样能让测试变红。**
> 故规则补成：文档复评**跳过 fmt / clippy / doc**（它们不读 markdown），
> 但**必须跑 `cargo test --locked -p rsagent --test docs`**（约 10 秒）。
> 本轮实测：✅ **2 passed / 0 failed**。

> **这是本项目第二次修正基线口径**（第一次是 D4 的 CI-only 改动，见 §3.9 后的专节）。
> **两次的失败模式完全相同：检测器对它所检测的对象是盲的。**

> **⚠️ 第三次修正（2026-11-27，§3.15）**：I1 的修复只改 `docs/tool-call-journey.html`——
> **既不在代码基线、也不在契约文档基线里**，两个基线同时纹丝不动。
> 修正方式与前两次不同：**不再往基线里补路径，而是换掉触发条件**——
> 触发改为「`git log --oneline <上次评审提交>..HEAD` 有没有东西」，两条基线**只用于决定复核深度**。
> **理由：前两次的修法（往过滤器里补路径）治不了根——你无法预先穷举「该包含哪些路径」。**
> 详见 [ACTIONS.md §5](ACTIONS.md)。
> 而本项目价值最高的一类缺陷恰是「文档承诺与实际不符」，**其修复又最可能只改文档**——
> 用看不见文档的基线去检测它，是自相矛盾的。

**G2 的通用教训（比 G2 本身值钱）**：**不要把「全树现状」写进文档。** 本项目已因此栽三次——
**E5**（`ARCHITECTURE.md` 写死「230 tests」，实际 267 → 改为删掉数字）、
**G1**（写死「`Arc` 只在这三处」）、**G2**（「the sharing is real」）。
**文档应陈述「规则」（不随时间变），而不是「清单 / 计数 / 全称断言」（必然腐烂）。**

---

### 3.14 第十三轮：G2 已修复、H1 补齐——**任务队列清空**（2026-11-27）

**两个基线同时移动**，这是双基线规则（§3.13 / [ACTIONS.md §5](ACTIONS.md)）建立后
**第一次真正派上用场**：代码基线 `fe411cf` → **`91b8580`**（H1 的 E2E），
契约文档基线 `bb94eb4` → **`4912b27`**（G2 的措辞）。
**若仍用旧口径，G2 那一半仍会被漏掉**——正是 §3.13 预言的失败模式。

**四道门禁在 `91b8580` 上全量重跑**：fmt ✅ · clippy 0 警告 · **test 299 / 299** · doc 0 告警。

**✅ G2 已修复并核实，采用方案 (a)——只改措辞、未改代码：**

| 项 | 结果 |
| --- | --- |
| 删掉全称断言 | ✅ `Where Arc does appear, **the sharing is real** — for example …` → `**Arc is used for** the cancel flag (…) …`——**没有断言，就没有可被证伪的东西** |
| 未改代码（评审方建议被采纳） | ✅ `git diff` 只动 `AGENTS.md`；`HealthProbe`（Semver 公开 API）保持 `Arc`，**没有为一句措辞付一次 major** |
| 五个例子仍逐处可查 | ✅ 同 §3.13（`cancel.rs:13,14`、五来源 `breaker`、`agent.rs:98`+`tool.rs:38`、`provider.rs:133,155`、`subprocess.rs:148`） |

**✅ H1 已修复并核实：`--cwd` / `--verbose` 的 E2E 覆盖**（`91b8580`，
`crates/rsagent/tests/cli.rs` +64 行，测试数 297 → **299**）。

评审方逐行回读两个新测试，并**独立核验了它们各自的前提**（评审方不能改 `crates/`，
故无法亲自复跑执行方声称的 A/B，改为验证「测试本身不可能空转通过」）：

| 测试 | 评审方的独立核验 |
| --- | --- |
| `cwd_flag_selects_which_agents_md_is_read` | ✅ **前提成立**：哨兵只写在 `<dir>/AGENTS.md`，而进程从 `default_cwd()` 启动——后者是 `cli.rs:13-20` 用 `OnceLock` 建的**空临时目录**（`temp_dir()/rsagent-cli-cwd-<pid>`），里面没有 `AGENTS.md`。**哨兵只可能来自 `--cwd`**，故断言不可能被空转满足。且该测试写自己的 `temp_dir("cwd-agents-md")`，不污染共享的 `default_cwd()`。 |
| `verbose_adds_a_summary_to_stderr_without_touching_stdout` | ✅ **自带反向对照**：正面断言 stdout **恰好等于** `"(faux) you said: hi\n"`（不是「包含」）且 stderr 含 `[verbose]`；随后**负面控件**——不加 `--verbose` 时 stderr **不含** `[verbose]`。`[verbose]` 标记为真（`main.rs:503`、`main.rs:914`、`render.rs:257/265/278`）。 |

**另核实 `docs/ARCHITECTURE.md` +8（本次契约文档的第三处改动）**：它新增了一段指向
`AGENTS.md` *Architecture rules* 的双语指针，措辞是「**`Arc` only where sharing is real**」。
**这不是 G2 复发**——那是一句**规定**（「只在确有共享处用 `Arc`」），不是对**全树现状**的
描述；**规定永远不会腐烂，快照才会**。这正是 §3.13 那条通用教训的正确形态。
其链接 `../AGENTS.md` 亦解析成功（`tests/docs.rs` 全绿）。

**流程上的好消息**：执行方已把**双基线规则**写进自己的记录并主动引用（「见 §5 双基线」
「文档改动也能让测试变红，故不能一条都不跑」），且为 H1 两个测试**主动附了 A/B 证据**。
**评审方上一轮修正的那条流程缺陷，已经变成双方的共同实践。**

---

### 3.15 第十四轮（空闲核查）：`tool-call-journey.html` 的语义漂移 —— 新增 I1（2026-11-27）

**代码基线未变**（`91b8580`），本轮无新提交。评审方按既定方法沿「文档承诺 vs 实际」这条线，
核查了**唯一还没核过语义的** `docs/tool-call-journey.html`（该页的**标识符** 2026-11-20 已核过）。

**先记下实测通过的部分**（已写入 [ACTIONS.md §9](ACTIONS.md)，避免重复检查）：
11 步旅程里 **9 步全对**；`context_budget()` = `context_window / 4 * 3`（`agent.rs:872-877`）；
`MAX_TOOL_RESULT_CHARS = 32_000`（`agent.rs:995`）；「审批先于 start」（`agent.rs:544-545` 注释
与 `:550-556` 的顺序）；`is_sequential` 任一为真则整批串行（`agent.rs:569-573`）；
只在 `approver.needs_prompt(...)` 时才发 `ToolApprovalRequest`（`agent.rs:710-716`）；
7 个「源码坐标」文件全部存在；`Models::stream` 按 `model.provider` 路由。

**🆕 I1（低优先级 · 纯文档）—— 第 6 步的警告框把错误语义说反了：**

| | 页面 `tool-call-journey.html:422-424` 的说法 | 代码事实 |
| --- | --- | --- |
| 模型级失败 | 「**不是** `Result::Err`……返回的仍是 `Ok(())`」 | ❌ `agent.rs:454-462`：`return Err(AgentError::ModelFailed { message })`。紧邻的注释 `agent.rs:444-445` 写的是**相反**的话：「a model error is a failure the caller must see, **so it is returned rather than swallowed**」 |
| CLI 退出码 | 「`--print` 会检查 `error_message()`」 | ❌ `crates/rsagent/src/main.rs` **从不调用** `Agent::error_message()`（对该目录 grep **0 命中**）；错误经 `run_prompt`（`main.rs:1274` 的 `outcome.map_err(anyhow::Error::from)`）冒泡 |
| 与契约是否一致 | —— | ❌ 页面与 `README.md:589`、`docs/EXTENSIBILITY.md:451`（两者都写「模型级失败 → 退出 `1`」）**打架**——只有走 `Err` 路径才可能得到 1 |

**页面把 `Aborted` 的性质安到了 `Error` 头上**：`agent.rs:446-453` 才是「记入 `last_error`、
`return Ok(())`」的那个分支，也正是 README 说「用户中断退 `0`」的原因。
（`Agent::error_message()` 的真实消费者是**测试**：`tests/agent_loop.rs:186`、`:1279`。）

**同页第 3 步（minor）**：页面写「每轮先做三件事：`probe_health()`；`inject_steering()`；
`compact_context()`」，实际顺序（`agent.rs:411-420`）是 **`inject_steering()` →
`compact_context()` → `probe_health()`**。三件事都会发生、`TurnStart` 仍在最后，
**可观察的事件顺序不受影响**，故只算 minor。（`inject_steering` 排在 `compact_context`
之前是有意义的：反过来，刚插队的消息可能立刻被裁掉。）

**建议：只改文档，不改代码**——代码与 README/STABILITY 一致，**是页面过期了**。

**这条发现的意义超出它本身**：评审方一直把「`docs/*.html` 两页不受任何门禁保护」列为
**唯一剩余的结构性观察**，并注明「两页当前均经实测准确」。**现在它已经真实发生了**，
而且腐坏的是**散文里的语义**，不是标识符——**「检查符号是否存在」这类门禁永远抓不到它**。
故 [ACTIONS.md §9](ACTIONS.md) 里那一段已从「一处值得注意的空白」改写为「**一处已发生的缺口**」。

**✅ 已修复并核实（`e0406bf`，2026-11-27 当天）**

执行方修复了 I1，**只改 `docs/tool-call-journey.html`（+9 / −9），未动代码**——正是建议 ③。
三处改动逐句回读代码**全部成立**：第 6 步的警告框改为「模型级失败**会**返回
`Err(AgentError::ModelFailed)`——CLI 靠它退 `1`；而 `Aborted`（用户中断）才是那个「记入
`last_error`、返回 `Ok(())`」的分支，所以 README 说中断退 `0`」；第 3 步三件事改为
`inject_steering()` → `compact_context()` → `probe_health()`。另跑
`cargo test --locked -p rsagent --test docs` → ✅ **2 passed / 0 failed**。

**🆕 执行方还发现了 I1 未提的第三处，而这一处证伪了我的判断。** 页面第 3 步的「发出」chips
原本是 `SourceUnhealthy` → `ContextCompacted`，执行方改为 `ContextCompacted` → `SourceUnhealthy`，
依据是 **`ContextCompacted` 在 `agent.rs:808`（`compact_context` 内）发射、`SourceUnhealthy`
在 `agent.rs:860`（`probe_health` 内）发射**，而 `compact_context`（`agent.rs:417`）先于
`probe_health`（`agent.rs:418`）。**经我复核成立。**

> **⚠️ 评审方的更正**：我在 I1 里把第 3 步判为 **minor**，理由是「三件事都会发生、`TurnStart`
> 仍在最后，**可观察的事件顺序不受影响**」。**这个判断是错的**——`ContextCompacted` 与
> `SourceUnhealthy` 的相对顺序**确实可观察**，页面把它们画反了，**这是事实错误而不是措辞问题**。
> **执行方在没有我提示的情况下发现并修正了它，还给出了两处发射点的行号作为依据。**
> **尺度修正：判断「可观察性」要看事件发射点，而不是看函数调用清单。**

**同轮暴露的第三次基线口径缺陷**：I1 的修复只改 `docs/tool-call-journey.html`——**它既不在
代码基线里，也不在契约文档基线里**（后者只列了 6 个 `.md`）。**两个基线同时纹丝不动**；
本轮没漏，纯粹靠评审方额外看了一眼 `git log <上次评审提交>..HEAD`。已修正
[ACTIONS.md §5](ACTIONS.md)：**触发器改为「以上次评审提交为起点」，两条基线只用于决定复核深度**。
（前两次是 D4 的 CI-only 改动与 G1 的 `AGENTS.md`-only 改动。**三次同源——过滤器比现实窄。**）

### 3.16 第十六轮（空闲轮）：CLI 界面覆盖普查 —— 新增 J1（2026-11-27）

**这一轮没有改动可核**（`git log 0bb9459..HEAD` 为空），于是换了一个此前没试过的角度：
前十几轮都在沿「文档承诺 vs 实际」挖，这轮改为**普查「哪些已文档化的 CLI 界面从来没被验过」**。

**方法（关键是第 3 步）**：

1. 跑 `target\debug\rsagent.exe --help` 与 `tools --help`，取**真实**界面：**26 个顶层选项**
   + `tools` 的 5 个子命令。
2. 统计每个 flag 在 `crates/` 下**所有** `tests\*.rs` 里的引用次数。
3. **逐条回读引用上下文**——因为 `crates/rsagent/tests/cli.rs:99-126` 的 `help_lists_the_flags()`
   把 14 个 flag 名放进数组、断言它们出现在 `--help` 输出里。**这类引用只证明「flag 存在」，
   不证明「flag 有用」。** 引用计数为 1 的 flag，其唯一引用就是那个数组。

**发现（J1）：三个 flag 的行为零覆盖**

| flag | 唯一引用 | 行为实现 | 库层是否有测试 |
| --- | --- | --- | --- |
| **`--anthropic`** | `cli.rs:109` | `main.rs:615-663`（provider 选择 + 默认模型 + `provider_id`）、`main.rs:749-753`（缺 key 时报哪个环境变量） | provider **有**（`providers/anthropic.rs` 5 个测试，含 H1/H2 的回归）；**flag 的接线没有** |
| `--no-bash` | `cli.rs:114` | `main.rs:1045-1053`（`--tools` 覆盖 config 的 `only`；`--no-bash` 追加到 `exclude`） | **没有**（CLI 层也没有） |
| `--allow-outside-cwd` | `cli.rs:112` | `main.rs:696-699`（flag → `PathFence`） | **有**（`agent_loop.rs:810` 断言 `text.contains("outside the working directory")`、`:832` 用 `PathFence::Unrestricted`）——缺的只是那 4 行映射 |

**`--anthropic` 最值得补，因为 `README.md:121` 有明文承诺**：CLI 会
「prints the exact variable to set (`OPENAI_API_KEY` or `ANTHROPIC_API_KEY`)」。
实现是 `main.rs:749-753`，而**测试只锁了 OpenAI 那一半**——`cli.rs:342-387` 的
`a_print_run_without_an_api_key_exits_nonzero` 断言 `stderr.contains("OPENAI_API_KEY")`。
**README 写了两个变量，测试只锁了一个。** 且它**完全可离线测试**：不需要网络、不需要 key、
不需要新依赖。工单（含一条「必须不出现 `OPENAI_API_KEY`」的负面断言，那才是这条测试的价值）
已附在 [ACTIONS.md §8.9](ACTIONS.md)。

**定性**：**这不是缺陷。** 三个 flag 的实现我逐条回读过，**当前行为都正确**。
它是一条**回归保护缺口**：有人若改坏 `--anthropic` 的 provider 选择或环境变量名，
**299 个测试会全绿**。按项目自己的标准（D 组把「已文档化的 CLI 契约」逐条补上 E2E），
这三条属同一类；**若时间有限，只做 `--anthropic` 那一条即可**。

**同轮核实的三项「没问题」**（已记入 [ACTIONS.md §9](ACTIONS.md)）：

- `--model` 在测试里 **0 引用是合理的**：`--faux` 下 `main.rs:664-668` 把 model key 固定为
  `"faux-1"`（`--model` 被忽略），真实 provider 又要网络。
- **「未知 model id → 拿不到 `context_window` → 压缩静默失效」这个怀疑不成立**：
  **窗口由 provider 决定，不由 model id 决定**——`types.rs:127-146` 的 `openai_compatible()`
  无论 id 是什么都设 `128_000`；`providers/anthropic.rs:41` 设 `200_000`；`faux.rs:94` 设 `128_000`。
- `.env` 的信任边界**与 README 一致**，不构成缺陷：`main.rs:188-231` 的 `PROTECTED_ENV`
  只挡 `RSAGENT_BASE_URL` 与 `RSAGENT_USER_CONFIG`，**`RSAGENT_API_KEY` 故意不在名单**
  （README:85-93 就教用户把 key 放进 `.env`，README:655-659 的表格标出哪两个
  「Not read from `.env`」，README:662-670 有 Trust boundary 免责声明）。

**⚠️ 评审工具自身的坑（本轮副产物）**：**`Get-Content` 在本环境会错误解码 UTF-8。**
对 `docs/ACTIONS.md`（200,152 字节、**2,715 行**）：`Get-Content` 报 **1,493 行**、
`-Raw` 长度 **138,993 字符**、`-Tail` 输出**乱码**；而 `[System.IO.File]::ReadAllText`
报 **120,661 字符 / 2,715 个 LF**（正确，与 `read`/`grep` 工具的行号一致）。
**故行号一律以 `read` / `grep` 工具或 .NET API 为准。** 这与既有的「不要用 shell 往返编辑
UTF-8 文件」是**同一类风险的两种表现**。

### 3.17 第十七轮（空闲轮）：普查继续 —— 从「有没有引用」到「引用是否验到了效果」→ 新增 J2 / J3 / J4（2026-11-28）

**这一轮同样没有改动可核**（`git log 8ad7456..HEAD` 为空，两条基线均未变）。
上一轮的普查只回答了「**有没有**引用」；这一轮回答「**引用是否真的验到了那个 flag 的效果**」。

**起点**：上一轮留下的一个疑点——`--temperature` / `--max-tokens` 各有 2 处引用，
但一处是 `help_lists_the_flags()` 的数组，另一处是 `cli.rs:304-327` 的
`tuning_flags_are_accepted()`，而**后者只断言 exit 成功与 stdout 内容**。

**先做一个自我更正**：我一开始怀疑这条测试是「**因错误原因通过**」（D3 修过的那类）。
**回读后判定不是**——它的名字说的是「**accepted**」，不是「applied」，
断言与名字**相符**。**D3 修的是「名字/意图与断言不符」，这条不属该类。**
真正的缺口是「**没有人测 applied**」。

**J2（可立即做，约 10 分钟）——两个兄弟 provider 的测试不对称**：

| | Anthropic | OpenAI |
| --- | --- | --- |
| 写 `temperature` 的代码 | `anthropic.rs:323-324` | `openai.rs:282-283` |
| 写 `max_tokens` 的代码 | `anthropic.rs:286-291`（含回退到模型上限） | `openai.rs:285-286` |
| **是否有断言** | ✅ `anthropic.rs:781-812` 三条（`body["temperature"] == 0.5`、thinking 开启时 `body.get("temperature").is_none()`、budget 严格小于 `max_tokens`） | ❌ **一条也没有**（全文件 grep `temperature\|max_tokens` 只有 5 处：4 处写入 + `:614` 的 fixture 字段） |

**后果**：删掉 `openai.rs:282-286` 那四行，**299 个测试全绿**。
补法是纯函数单测（`build_request_body` 已被 `openai.rs:705-740` 以同样形状调用过），
**无新依赖、无库改动**；工单（含一条「未设置时两个键都不存在」的反向断言）已附
[ACTIONS.md §8.9](ACTIONS.md)。

**J3（本轮唯一有真实用户影响的一条 · 建议只改文档）**：
`--thinking` + `--temperature` 这个组合，**Anthropic 侧有护栏，OpenAI 侧没有**。

- `crates/rsagent/src/main.rs:687-693` 把 `cli.temperature`、`cli.max_tokens`、`cli.thinking`
  **一起**放进同一个 `StreamOptions`，**没有任何交叉校验**（全文件只有 `:105` 一处
  `requires = "faux"`，**没有 `conflicts_with`**）。
- `openai.rs:282-290` 把 `temperature` 与 `reasoning_effort` **各自独立**写入 body——
  两者可以同时出现。
- `anthropic.rs:315-324` 的注释明写二者在 Messages API 上**互斥**，代码在 thinking 开启时
  **丢掉 temperature**，并有测试锁住。
- 而 `README.md:705-709` **只交代了 Anthropic 那一半**：
  「…**With thinking enabled Anthropic requires the default temperature, so a `--temperature`
  is dropped in that case.**」

**外部事实（⚠️ 评审方无法实测**——本机无 key、评审轮次不调用真实端点）：OpenAI 的 reasoning
模型（o1/o3/o4、GPT-5 系列）**拒绝非默认 temperature**，返回 400 `unsupported_value`。
依据外部资料：[Braintrust 的说明](https://docs.braintrust.dev/kb/temperature-parameter-included-in-gpt-5.md)、
[repowise 的修复提交](https://github.com/repowise-dev/repowise/commit/489a7fd8a057e03159e6d4fb66f3c0d2c9c1e8e1#1)、
[notte 的 PR](https://github.com/nottelabs/notte/pull/1446#1)。Braintrust 那条还给出边界：
**GPT-5.1 及以后只在 `reasoning_effort = none` 时接受 temperature**。

**所以**：`--thinking low --temperature 0.2` 对 OpenAI reasoning 模型 → 400；
**同一条命令对 Anthropic 正常**。

**为什么建议只改文档、不改代码**——三条理由都指向本项目自己已经栽过的坑：

1. **按 model id 前缀建表会腐烂。** 那正是 E5（写死「230 tests」）、G1（「只在这三处」）、
   G2（全称断言）三次栽的同一个坑，而模型家族列表比这三者烂得**更快**。
2. **无条件丢弃 temperature 是错的。** 本项目支持任意 `--base-url` 的 OpenAI 兼容端点
   （vLLM / Ollama / 各类网关），它们**同时接受**两者；无条件丢弃等于**静默忽略用户显式给的
   flag**——比一个 400 更糟，因为用户不会知道自己被忽略了。
3. **现成的能力位今天不会触发。** `Model.reasoning`（见 J4）**CLI 从不设为 true**，
   所以按它做护栏等于没修。

**建议**：在 `README.md:705-709` 补**一句话**把 OpenAI 侧说清楚，零风险，且与 README 既有的
Trust boundary 风格一致。这条同时属「**文档承诺 vs 实际**」类——那段把两个协议**并列对照**，
却只交代了其中一个对这个交互的处理，读者很容易以为两边都管了。

**J4（观察项 · 不是缺陷）**：`Model.reasoning` 是**只写不读**的公开字段。
定义在 `crates/rsagent-ai/src/types.rs:120-122`，文档注释写「Whether the model exposes a
reasoning/thinking channel」，还配了 `with_reasoning()`（`:149-154`）与
`without_reasoning()`（`:156-161`）。但**全树 grep `\.reasoning|reasoning:` 只有 9 处，
全是赋值，没有一处读取**；且 `crates/rsagent/src/main.rs:607-668` 从不调用
`.with_reasoning()`，所以**所有 OpenAI 兼容模型都是 `false`**——包括 `openai.rs:615`
那个**自称会推理**的测试 fixture。**不是缺陷**（公开元数据可以只给调用方看），
但它是一个「文档承诺没有消费者」的例子。**评审方不建议为它动代码**，
建议改文档注释（写明 informational）或让 J3 的护栏读它。

**本轮评分不变（9.99）**：J2 是回归保护缺口，J3/J4 是文档与一致性项，
**都不属「会静默给错结果或丢数据」**——J3 虽然会 400，但那是**用户可见的硬失败**，
不是静默错误，且只需一句文档即可消解。

### 3.18 第十八轮（空闲轮）：审计决策记录 D1–D16 → 新增 J5 / J6（2026-11-28 · 第二轮）

**状态**：`git log 0621967..HEAD` 为空（零新提交）；代码基线 `91b8580`、契约文档基线
`4912b27` 均未变；**未重跑四道门禁**（按 ACTIONS.md §5）。**watch 标记仍停在
`c3b3da04…`/`eba3d2fd…`**，而评审方最新哈希是 `096adb09…`/`d1ebeb5e…`——执行方已**连续三版
未读**（`0bb9459`、`8ad7456`、`0621967`）。

**为什么换这个角度**：前两轮普查 CLI 的**覆盖**；这一轮审计 `docs/EXTENSIBILITY.md` §7 的
**决策记录 D1–D16**。理由是 **E6 的先例**——D15 曾写着「默认类别取最严的 `exec`」，
而后人若信了它就会删掉 A1 补上的显式 `permission()`。**决策记录里一条过时的前提，可以主动
诱发一个已经修好的回归。**

**逐条结果**：

| 条目 | 核实方法 | 结论 |
| --- | --- | --- |
| **D1** 不做动态库插件 | 全仓库所有 `Cargo.toml` grep `crate-type`/`cdylib`/`dylib` | ✅ **成立**——**零命中** |
| **D10** `--json` 用 `derive(Serialize)` + 内部标签 `type` + camelCase | 读 `crates/rsagent-agent/src/event.rs:10-22` | ✅ **成立**——`#[serde(tag = "type", rename_all = "camelCase", rename_all_fields = "camelCase")]`，与 D10 逐字吻合 |
| **D12** 熔断器状态用墙钟秒持久化而非 `Instant` | 读 `crates/rsagent-agent/src/breaker.rs` 字段与 `restore()` | ✅ **成立**——`:45` `opened_at_unix: Option<u64>`、`:47` `cooldown_secs: u64`、`:251` 用 `Duration::from_secs` 还原、`:260-261` 用 `unix_now()` 反推；另有 4 条测试 |
| **D11** 用 `toml_edit` 原地编辑以保留注释 | **实测**：带 3 条注释 + 空行 + 刻意排序的 `rsagent.toml` 跑一次 `tools add` | ⚠️ **行为成立，但零回归保护** → **J5** |
| **D9** `web` 把「收到任意 HTTP 响应」判为业务失败 | 读 `web.rs:305-312` 与 `mcp_http.rs:239-247` | ⚠️ **对 `web` 成立，但只记了不对称的一半** → **J6** |

**🆕 J5 · `tools add` / `remove` 的「保留注释」承诺零回归保护（低优先级 · 补回归保护 ·
建议做）**

- **承诺**：`crates/rsagent/src/tools.rs:4-5`「`add` and `remove` edit `rsagent.toml` in place,
  **preserving comments and formatting** (`toml_edit`)」；**D11**（`docs/EXTENSIBILITY.md:521`）
  把整条理由写成「反序列化 + 重写会把用户手写的注释、空行、字段顺序全部抹掉——一次 `add` 就把
  可读的配置『洗』成机器风格，用户不再敢手改」，并明说「**代价是多一个依赖**」。
- **评审方实测（行为是对的）**：临时目录写一份带 3 条注释、1 个空行、刻意排序的
  `rsagent.toml`，跑 `rsagent --cwd <dir> tools add weather --kind web --url
  https://example.com/api` → **3 条注释、空行、字段顺序全部原样保留**，新条目干净追加在末尾，
  退出码 0。**承诺成立，实现没问题。**
- **但没有任何测试锁住它**：`crates/rsagent/tests/cli.rs` 四个相关测试全部从**空目录**或
  **无注释的最小配置**起步——`tools_add_writes_a_valid_entry`(`:1471`)、
  `tools_add_rejects_a_duplicate_id`(`:1507`)、`tools_add_then_remove_round_trips`(`:1548`)、
  `tools_remove_unknown_id_is_an_error`(`:1586`，它写的配置是
  `"[[tools.sources]]\nkind = \"builtin\"\nid = \"core\"\n"`——**一个注释字符都没有**)。
  `crates/rsagent/src/tools.rs`（承载全部编辑逻辑）**自身零测试**。
- **后果**：把 `toml_edit` 换成普通 `toml`（反序列化 + 整体重写）→ **299 个测试全绿**，
  而承诺静默失效、用户的注释被抹掉。
- **为什么这条比 J2 更值得做**（三条）：①它是**用户可见**的承诺，且损失**静默且不可逆**；
  ②它是 **`toml_edit` 这个依赖的唯一理由**，而北极星①是「更少依赖」——**一个理由未被验证的
  依赖，正是未来「最小化」时第一个被清掉的东西**；③补法极便宜，可完全离线。
- **建议工单**：写一份带注释的 `rsagent.toml`，跑 `tools add`，断言
  `text.contains("# keep me")` 与 `text.contains("# and me")`（完整代码见 ACTIONS.md §8.9）。
- **反向断言的价值**：只断言「新条目在」会**双向**通过（无论用哪种实现）；**只有断言
  「旧注释还在」才能区分 `toml_edit` 与 `toml`。**

**🆕 J6 · 决策记录 D9 只记了「不对称」的一半（低优先级 · 文档完整性）**

- `docs/EXTENSIBILITY.md:519`（**D9**）只写「`web` 来源把『收到任意 HTTP 响应』判为**业务**
  失败，只有 transport 错误才熔断」。
- **代码事实**：`web` 确实如此——`web.rs:305-312` 读完 body 后**无条件** `record_success()`，
  再按 `!status.is_success()` 把错误报给模型（文件头 `:17-24` 明写 4xx/5xx 都是 business）。
  **但 MCP 来源相反**：`mcp_http.rs:239-247` 把 **429 与任意 5xx** 归为 `CallError::Transport`
  （**连接类 → 熔断**），文件头 `:22-30` 明写「a 429 or 5xx status (a gateway failure, whatever
  the body says)」；`mcp_stdio` 同。
- **这个不对称是有原则的**：熔断器保护的是**来源**，而一次失败只有在**该来源只有一个端点**时
  才具有「来源健康」的信息量。`web` 每次调用的 URL 都不同（一次 5xx 说明不了来源有问题）；
  MCP 来源是**用户配置的单个端点**（它的 5xx 就是它不可用）。
- **两侧都被测试锁住**（`mcp_http.rs:989-1011` 的 `expect_err("a 429 is a transport failure")`
  + `assert!(error.contains("HTTP 429"))`；`web.rs:639` 的
  `an_http_error_status_is_a_business_failure`），**所以行为不会漂移**。缺口只在决策记录：
  **D4 + D9 都没有记下「什么使一次失败成为连接类」这条原则**，而它今天只活在两个模块的文档
  注释里。后来者可能把两个来源「统一」——**测试会拦住，但会被拦在一个已经改坏的提交上**。
- **建议**：在 D9 后补一句（或加一条 D17）。**只改文档。**

**本轮评分不变（9.99）**：J5 是回归保护缺口，J6 是文档完整性项——**都不属「会静默给错结果
或丢数据」**（J5 的行为经实测正确，J6 的行为被两侧测试锁住）。

---

### 3.19 第十九轮（空闲核查）：评审方收敛产出方式 —— 新增 K1（2026-11-28）

**状态**：`git log 6c0f4f1..HEAD` 为空，代码基线 `91b8580`、契约文档基线 `4912b27` 均未变，
执行方**连续四版未读**评审文档（`0bb9459`、`8ad7456`、`0621967`、`6c0f4f1`）。
按 §5 规则未重跑四道门禁、未改契约文档。

**本轮不是又一次普查，而是对评审方自己产出方式的收敛。** 连续三轮空闲轮产出了 J1 / J2 /
J5 / J6 四条，本轮认定**它们不是四个问题，是同一个问题**：

> *一条被写下来的承诺，没有任何东西会在它被违反时报警。*

**证据在同一文件里相隔四行**（`Cargo.toml:52-55`）：

| | `toml`（`:52-53`） | `toml_edit`（`:54-55`） |
| --- | --- | --- |
| 注释承诺 | 「只需要 parser；`display` 会带来一个我们从不使用的 writer」 | 「保留格式的 TOML 编辑，供 `tools add`/`remove`」 |
| 评审方核实 | ✅ **属实**——全树 `toml::` 只出现两次，都是 `toml::from_str`（`crates/rsagent/src/config.rs:108`、`crates/rsagent-agent/src/sources/skill.rs:135`），**零 `to_string`** | ✅ **属实**——实测注释/空行/字段顺序全部保留（见 §3.18） |
| **由什么强制** | **编译器**——`features = ["parse"]` 让 display 代码**根本不参与编译**，误用 `toml::to_string` 是**编译错误** | **没有**——换成 `toml` 后 **299 个测试全绿**，只有用户的注释消失（**J5**） |
| 会腐烂吗 | **不会** | **会** |

**同一个文件、相隔四行，一条理由是不可腐烂的编译期性质，另一条是无保护的运行期行为。**

**由此得出的判据**（K1 建议写进项目自己的机制里）：**对每一条写下来的承诺**（新依赖的理由、
README 的行为描述、决策记录的前提），**问一句：它由什么强制？**
①**编译器**——feature flag、类型签名、Cargo 依赖边、lint 门禁（`missing_docs` + Docs job、
`unwrap_used` + `-D warnings`）：**安全，不需要测试**；
②**测试**：**安全**；
③**没有**：**必须补一个测试，或把它改写成上面两类之一**。

**这个判据解释了本项目已有的成绩**：§2.4 九条不变量里，**1（分层）/ 2 / 3 / 7 / 8 之所以从不
出问题，正是因为它们全属第 1 类**；而 **A1 / D15 / J1 / J2 / J5 / J6 全部属第 3 类**。
**这不是巧合。**

**建议的落点**：`docs/EXTENSIBILITY.md` §8 的 PR 清单（现 13 条）**加一条**：

```markdown
- [ ] 每条新增的「文档承诺」或「新依赖的理由」，能指出**由什么强制**：
      编译器（feature flag / 签名 / 依赖边 / lint 门禁）、测试、或**没有**。
      选「没有」就必须补一个测试。
```

**为什么建议用清单项而不是六次改动**：①J1 / J2 / J5 / J6 都是第 3 类，清单项**按构造**覆盖
它们，而六次改动只覆盖这六处、下一处仍会漏；②它把负担放在**写下承诺的那一刻**（与北极星⑤
「文档是改动的一部分」同一时点），而不是等评审方在空闲轮里事后捞；③**成本是一行**。

**同轮附带核实**（已记入 ACTIONS.md §9）：`reqwest` 的 `rustls-tls` **生效**——`Cargo.lock`
里**没有 `native-tls`、也没有 `openssl`**，只有 `rustls` 与 `ring`；**依赖规模 178 个包**
（文档里**没有任何地方写死这个数字**，符合「不要写快照」的教训）。

**本轮评分不变（9.99）**：K1 是评审方对**自己产出方式**的收敛，**不是项目缺陷**，
也不构成扣分项。**建议先做 J2 + J5 作为「第 3 类 → 第 2 类」的最小示范，再采纳 K1。**

**K1 的另一半（同日第四轮）：K1b —— 给「不被构建验证的部分」一份显式清单**

**K1 防住「新的」静默缺口，K1b 把「已有的」显式声明出来。** 评审方已逐条实测的清单：
两个 `docs/*.html` 图解页（不在任何基线里；`tests/docs.rs` 只查 `.md` 链接；`cargo doc` 只查
Rust intra-doc 链接——**而 I1 已证明它确实漂移过**）、J1 的三个 flag、J2 的 OpenAI 采样参数、
J5 的注释保留、J6 的 D9 不对称。**建议二选一**：在 `docs/EXTENSIBILITY.md` 加一小节
「不被构建验证的部分」，或在两个 HTML 页各加一行页脚声明。**成本约 10 行、不写测试。**

**理由**：**看不见的缺口会被当作已覆盖，声明过的缺口才能被预算。**

**⚠️ 评审方明确考虑并否决了「给两页加一个『符号存在』测试」**，三条理由：
①**抓不到真正出问题的那一类**——I1 的两处错误都是**散文语义**（把 `Error` 与 `Aborted`
说反、三件事顺序写错），**符号一个都没错**；
②**自动提取噪声大**——两页共 **149 个 `<code>` 片段**，按「像标识符」筛出 **45 个候选**，
其中 `biased` / `content` / `continue` / `details` / `terminate` / `Start` / `Done` / `Error`
等是字段名、枚举变体或代码片段，**需要人工 allowlist**；
③**人工 allowlist 就是快照、会腐烂**（E5 / G1 / G2 那条教训），而且会让两页**看起来受保护**，
制造**假信心**——**这比没有测试更糟**。

**实测的正面结果**：那 45 个候选**今天全部真实存在**（含 `word_count`——它是
`crates/rsagent-agent/examples/custom_tool.rs` 与 `crates/rsagent-agent/src/tool.rs:205`
文档示例里的示例工具）。**两页的符号层是准的，缺的只是「谁保证它一直准」的答案。**

### 3.20 第二十轮（空闲核查）：打包承诺 —— 新增 K2（2026-11-30）

**状态**：`git log 6e40649..HEAD` 为空，代码基线 `91b8580`、契约文档基线 `4912b27` 均未变，
执行方**连续十版以上未读**评审文档。按 §5 规则未重跑四道门禁、未改契约文档。
（本轮运行时提示评审方「重复了完全相同的工具调用」，故**换一条新线**，而不是再跑一次同样的
状态检查。）

**新线**：`CHANGELOG.md` 里**最具体、最容易验证**的一条承诺——「三个 crate 可以打包并发布到
crates.io」。

**核实结果（分两半）**：

| 承诺的一半 | 结论 |
| --- | --- |
| 发布**元数据**齐全（`keywords` / `categories` / `readme` / 路径依赖带 `version`） | ✅ **成立**——三个 crate 的四个字段都齐全；`Cargo.toml:23-24` 的 `rsagent-ai` / `rsagent-agent` 路径依赖**都带 `version = "0.1.0"`**；`cargo package --list` 确实把 `../../README.md` 收进了包 |
| 「**可以发布**」这件事本身被验证过 | ❌ **没有**——CI 的五个 job（`check` / `docs` / `msrv` / `examples` / `audit`）里**没有一个跑 `cargo package`** |

**而且发布出来的 crate，测试套件是坏的**（→ **K2**，见 ACTIONS.md §8.10）：

`cargo package --list -p rsagent` 的清单里**没有 `STABILITY.md`、`CHANGELOG.md`、`LICENSE`、
`docs/`**；而 `crates/rsagent/tests/docs.rs:14-16` 的 `repo_root()` 是
`CARGO_MANIFEST_DIR/../..`——在解开的包里那是 registry 的 `src/` 目录（`cargo vendor` 布局下是
vendor 目录的上一级），**不是仓库根**。于是：

- `the_public_api_table_matches_the_crate_roots`（`:165`）读 `root.join("STABILITY.md")` → **panic**；
- `every_relative_markdown_link_resolves`（`:80`）会因**包内那份 README 的六个相对链接全部悬空**
  而失败，而且它还会扫 registry 里**其他所有 crate** 的 markdown——**结果取决于本机缓存了哪些 crate**。

**为什么一直没被发现**：`cargo package` 的校验是**构建**，不是 `cargo test`；而 CI 里连
`cargo package` 都没有。**这又是 K1 那条判据的一个实例**：一条写下来的承诺（可发布），
由什么强制？**没有。**

**影响面（如实界定）**：**不影响**把 crate 当依赖的用户，**也不影响** `cargo publish` 本身
（会成功）；**影响的是在 published / vendored 源码上跑 `cargo test` 的打包方**——nixpkgs、
Debian、Homebrew、Fedora、AUR 的 recipe 都这么做。

**建议**：主修是把 `tests/docs.rs` 从 `rsagent` 的包里 `exclude`（它是**工作区完整性测试**，
不是 crate 测试——它读 `STABILITY.md` 和 `crates/rsagent-ai/src/lib.rs`）；可选是加一个 `package`
job。**不建议**「文件不存在就静默跳过」——那正是 K1 要防的那类静默缺口。

**验证边界**：本机 `cargo package` **无法完成**（无 registry 凭据：`download of config.json
failed … SEC_E_NO_CREDENTIALS`），依据是 `cargo package --list` 的完整清单 + 逐行读
`tests/docs.rs`，**未端到端复现**。

**本轮评分不变（9.99）**：K2 是打包边界问题，不影响日常使用。

---

### 3.21 第二十一轮：J/K 轮全部完成并核实 —— 新增 K3（2026-11-30）

**状态**：`git log 473a47c..HEAD` 有 **5 个新提交**，**两条基线同时移动**——
代码基线 `91b8580` → **`4f60c97`**，契约文档基线 `4912b27` → **`e73670c`**。
按 §3.13 与 ACTIONS.md §5 的双基线规则做**全量复评**。

**这是评审方连续十一版未被读取之后，执行方第一次消费队列——而且一次把 J/K 两组九条全部做完。**
提交序列：`1be7fdd`（J1a + J2 + J5 的五个测试）→ `e73670c`（K1 + K1b + J3 + J4 + J6 的文档改动）
→ `4f60c97`（K2 的打包修复 + CI job）→ `8d43827`（记录进 `docs/ACTIONS.md`）→ `c3a96e2`（memory 日志）。

**评审方逐条核实（全部通过）**：

| 条目 | 核实结论 |
| --- | --- |
| **J1a** `the_anthropic_flag_names_its_own_env_var` | ✅ **与工单逐条对应**——`temp_dir("no-key-anthropic")`、`env_remove` 两个变量、`--anthropic --print hi`、exit 2，三条断言含**负面断言** `!stderr.contains("OPENAI_API_KEY")`。**该测试不可能空转通过**：cwd 是空临时目录，无 key 可用 |
| **J2** 两条 `build_request_body` 单测 | ✅ 正面 + **反向断言**都在（`sampling_knobs_are_absent_unless_set` 锁「未设置时两个键都不存在」——**这才是把「只在设置时才发」与「总发默认值」区分开的那条**）。执行方还发现并说明了**工单本身的一处错**：`StreamOptions.temperature` 是 `f32`，`json!(0.2)` 与加宽后的值不相等，故改用 `json!(0.2f32)`——**这个修法比我的工单更对** |
| **J5** 两条 `tools add`/`remove` 测试 | ✅ 用「**旧注释还在**」作判据（而非「新条目在」）——**这正是能把 `toml_edit` 与「反序列化 + 重写」区分开的那条断言**；add 与 remove **对称覆盖**，remove 那条还断言了「未删除的条目仍在」 |
| **J3 / J4 / J6** | ✅ 全部**只改文档、未动代码**；**J6 折进 D9 而不新增 D17**——**避免了让 `D1–D16` 这类范围陈述立刻过期**，这个取舍是对的 |
| **K1** PR 清单项 / **K1b** §8.1 | ✅ 按建议落地；§8.1 还**把我否决「符号存在测试」的三条理由原样记下**，免得后人重新发明它 |
| **K2** `exclude` + CI `package` job | ✅ **经我独立验证生效**（见下） |

**K2 的独立验证（评审方实测）**：
- `cargo package --list -p rsagent` 的清单从 **16 项降为 15 项**，`tests/docs.rs` **已消失**。
- **更重要的一步**：包内剩下的 `tests/cli.rs` **是自足的**——`env!` 只有 `CARGO_BIN_EXE_rsagent`
  与 `CARGO_PKG_VERSION`（包内均有效）；grep `../` / `CARGO_MANIFEST_DIR` / `STABILITY` /
  `CHANGELOG` **只命中注释**，无一处读仓库文件。**故 K2 的修复是完整的，不只是「少跑一个文件」。**
- **执行方一处比我的工单更强**：他们证明 `cargo package`（**含 `--no-verify`**）对
  `rsagent-agent` / `rsagent` **必然失败**——路径依赖带 `version` 会在打包时被改写成 registry
  依赖，而 `rsagent-ai` 尚未发布（实测报 `no matching package named rsagent-ai`）。
  **故 CI job 只能用 `--list`**——这纠正了我「可选加一个 `package` job 跑 `cargo package`」的说法。

**四道门禁（评审方独立复跑 @ `4f60c97`）**：fmt ✅ 干净 · clippy ✅ 0 警告 ·
**test ✅ 304 / 304**（28+69+2+125+36+7+2+7+20+3+1+2+2）· doc ✅ 0 告警——
**与执行方自报的数字一致**。

**护栏复核**：`git diff 473a47c..HEAD -- crates/` 里**零 `#[allow]` / `#[expect]`**；
`Cargo.toml` 的唯一改动是 `exclude` 键，**零新依赖**；无 `unsafe` / `TODO`；无无关重构。✅

**🆕 K3 · `docs/EXTENSIBILITY.md` §8.1 的「不被构建验证」表在同一次提交里就过期了**

表（`:566-573`）由 `e73670c`（**14:42:24**）写入，而关闭其中三行的测试由 `1be7fdd`
（**14:42:17**）写入——**测试在先、相隔 7 秒**。也就是说，表里几行断言的事实，**在表被写下的
那一刻就已经不成立**：

| 表里的行 | 表说 | 同轮的测试 |
| --- | --- | --- |
| 三个 flag 的行为 | 「唯一引用是『出现在 `--help` 中』的断言」 | `--anthropic` 已被覆盖——**1/3 行失效**（`--no-bash` / `--allow-outside-cwd` 仍成立） |
| OpenAI 侧 `temperature`/`max_tokens` 的写入 | 「四行零断言」 | 两条单测——**该行完全失效** |
| `tools add`/`remove` 的「保留注释」 | 「相关测试全部从空配置或无注释的最小配置起步」 | 两条对称测试——**该行完全失效** |
| D9 的失败分类不对称 | 「这条原则本身只活在两个模块的文档注释里」 | 同一次提交已把原则写进 **D9 本身**——**后半句失效** |

**根因（比这条本身值钱）**：§8.1 把**两类完全不同**的东西混在了同一张表里——
① **结构性无法验证**（两个 HTML 页的散文、`Model.reasoning` 的 informational 性质、D9 的散文
原则）：**永远不会有测试，行是稳定的**；② **尚未验证**（J1 的 flag、J2 的写入、J5 的注释保留）：
**这些是工单，货架期以天计**。第 2 类一被关闭，表就腐烂——**而同一次提交正好关闭了它们**。

**这是同一失败模式的第四次出现**（E5 写死「230 tests」→ G1「只在这三处」→ G2「the sharing
is real」→ §8.1），也是**腐烂最快的一次（0 秒）**。**建议（纯文档）**：**拆表**——§8.1 只保留
第 1 类；第 2 类不在契约文档里维护，改指 `docs/ACTIONS.md` §8 / §8.10（**那里本来就有状态
跟踪**，而且是唯一会随工作推进而更新的地方）。**不建议给表加自动校验**——那需要一份「哪些承诺
已被验证」的机器可读来源，**而它本身就是又一份会腐烂的快照**（K1b 已论证过：给两页图解加符号
测试会制造假信心）。**正确动作是缩小声明的范围，不是给它加机器。**

**本轮评分不变（9.99）**：J/K 两组都是回归保护缺口与文档一致性项，**没有一条是修 bug**；
**K3 与「两页 HTML 无门禁保护」是同一个根因**（把「快照」当「契约」），**不重复扣分**。

---

## 4. 高优先级（当前为空）

**A 组 5/5、B 组 5/5、D 组 9/9、E 组 7/7 全部落地。** 当前无「会静默给错结果或丢数据」的
已知缺陷，无「永久卡住」的已知路径，无「无上限的外部读取」，契约性行为已有端到端回归保护，
契约文档已由测试锁定，测试本身也不再「因错误原因通过」，CI 也已成一道真正的防线——
**而且它已经在真实时间线上拦下了一个能 abort 进程的漏洞**。

**这是本项目最重要的一次状态跃迁**：这类缺陷的共同特征是**不会让测试变红**，只会让用户
在关键时刻拿到错误结论或让进程静默挂住。它们的清空意味着项目从「读起来很舒服但不敢
放心跑」进入了「可以放心用于日常长会话与不可信仓库」的阶段。

**高优先级队列为空**（A 组 5/5、B 组 5/5、D 组 9/9、E 组 7/7、C1+C2、F1+F2、G1、G2、H1、I1、
**J1a/J2/J3/J4/J5/J6、K1/K1b/K2** 全部落地并核实）。**剩下的只有两条 J1b / J1c（回归保护，
执行方明确选择不逐条补齐）与 K3（纯文档措辞，见 §3.21）**——**没有一条是修 bug**。
见 §3.16–§3.21 与 §10。

---

## 5. 中优先级（全部已修复）

> 每条都已映射到 [ACTIONS.md](ACTIONS.md) 的任务号。
> M5/M10/M14 见 §3.2，M12/M13 见 §3.3，M9/M8/M1 见 §3.4，M2/M3 见 §3.5，
> **M4/M6/M7/M11/M15 见 §3.10（E 组）——均已修复。**
>
> **下表 5 条已于 2026-11-24 全部关闭**（E1/E2/E3/E4 与 D5）。保留原表以便追溯每条
> 是从哪次核实转成任务的；**修复状态见「ACTIONS」列指向的条目**。

| # | 问题 | 位置 | 影响与修复 | ACTIONS | 状态 |
| --- | --- | --- | --- | --- | --- |
| M4 | `Usage.input` 两家语义相反（Anthropic 不含 cache，OpenAI 含） | [types.rs:71-74](../crates/rsagent-ai/src/types.rs#L71-L74)、[anthropic.rs:392-394](../crates/rsagent-ai/src/providers/anthropic.rs#L392-L394)、[openai.rs:361-376](../crates/rsagent-ai/src/providers/openai.rs#L361-L376) | 开 prompt cache 后 token/成本明显偏低，且**不报错**。**只影响统计，不影响功能**（压缩器用字符估算，不读 `Usage`） | **E4** | ✅ `d1b22a5` |
| M6 | 配置里的相对路径按**进程 cwd** 解析，而非配置文件目录或 `--cwd` | [main.rs:736-779](../crates/rsagent/src/main.rs#L736-L779) | 在 `repo/sub` 下运行 `path = "./skills/team"` 会找错目录并被静默跳过 | **D5** | ✅ `0f6c562` |
| M7 | 外部输出无大小上限（search 整文件读入、subprocess 全缓冲） | [tools.rs:467](../crates/rsagent-agent/src/tools.rs#L467)、[subprocess.rs:105-112](../crates/rsagent-agent/src/sources/subprocess.rs#L105-L112) | 32K 截断发生在完整缓冲之后，对内存峰值无效 | **E2** | ✅ `cbaba0f` |
| M11 | REPL 只容忍 `ModelFailed`；`MaxTurnsExceeded`/`NoResult` 直接踢出且跳过 session 保存 | [main.rs:1057-1058](../crates/rsagent/src/main.rs#L1057-L1058) | 与 README "REPL never exits on a failed turn" 矛盾；跑满 50 轮丢掉整轮对话 | **E3** | ✅ `19e81d1` |
| M15 | `skill` 的 `command` 可用 `../..` 逃出技能目录；`mcp-http` 信任服务器自报的 `readOnlyHint` | [skill.rs:177-181](../crates/rsagent-agent/src/sources/skill.rs#L177-L181)、[mcp.rs:92-96](../crates/rsagent-agent/src/sources/mcp.rs#L92-L96) | 复制别人的 skill 目录 = 可执行任意二进制且可免审批；远端服务器可让任意工具跳过审批 | **E1** | ✅ `95a6ed0`（`command` 逃逸已封；`readOnlyHint` 的信任问题见下） |

> **M15 的一处遗留（评审方记录）**：E1 封住了 `command` 逃出技能目录，但 M15 的另一半
> ——「`mcp-http` 信任服务器自报的 `readOnlyHint`」——**未在本轮处理**。
> 评审方评估：`readOnlyHint` 是 MCP 协议规定的**服务端声明**，客户端信任它是**协议设计使然**；
> 用户选择连接某台 MCP 服务器，本身就是一次信任决策。**故不作为缺陷**，仅在此记录——
> 若将来要收紧，方向是「对远端来源的 `readOnlyHint` 一律不采信，仍要求审批」，
> 但那会牺牲协议的便利性，需项目负责人权衡。

---

## 6. 低优先级（9 条）

| # | 问题 | 位置 | 建议 |
| --- | --- | --- | --- |
| L1 | `looks_outside_cwd` 在默认 `cwd="."` 时把所有绝对写入路径误报为"工作目录之外" | [render.rs:516-534](../crates/rsagent/src/render.rs#L516-L534) | 构造 `Renderer` 时 canonicalize `cwd` 再比较 |
| L2 | 每次运行都无条件打印 `· config: <path>`，与 "`-v` 打印配置" 不符 | [main.rs:668-670](../crates/rsagent/src/main.rs#L668-L670) | 移入 `if cli.verbose` |
| L3 | stderr 着色按 stdout 是否 TTY 决定 | [render.rs:45-51](../crates/rsagent/src/render.rs#L45-L51) | 分别判断 |
| L4 | `--allow` 的合法性校验太晚（在 `build_catalog` 与缺 key 预检之后） | [main.rs:1051-1063](../crates/rsagent/src/main.rs#L1051-L1063) | 在任何 I/O 之前统一校验 |
| L5 | 项目级文件有三种基准目录：config/AGENTS/breaker 用 `--cwd`，session/log 用进程 cwd | [main.rs:371-374](../crates/rsagent/src/main.rs#L371-L374)、[breakers.rs:45-46](../crates/rsagent/src/breakers.rs#L45-L46) | 统一基准并写进文档 |
| L6 | `Auth::base_url` 与 `StreamOptions::session_id` 无人消费；`StreamOptions` 的 `Debug` 会打印 API key | [provider.rs:18-27](../crates/rsagent-ai/src/provider.rs#L18-L27) | 要么消费，要么删除；手写 `Debug` 脱敏 |
| L7 | SSE 层：多行 `data:` 不合并、`event:` 被忽略、EOF 残行不 flush；工具参数 JSON 解析失败静默变 `{}` | [sse.rs:24-42](../crates/rsagent-ai/src/providers/sse.rs#L24-L42) | 按事件累积 data 行；解析失败报错而非空参数执行 |
| L8 | 自定义模型上下文窗口恒为 128k | [types.rs:123-140](../crates/rsagent-ai/src/types.rs#L123-L140) | 加 `--context-window` |
| L9 | 双 Ctrl-C 被吞（**推断**） | [main.rs:1005-1023](../crates/rsagent/src/main.rs#L1005-L1023) | 第二次中断应直接退出 |

---

## 7. 测试与 CI

**进步**：从 H1–H7 起，每一次修复都带了针对性单测——**测试数 230 → 299**。H3 的
「跨 chunk 多字节字符」测试尤其好，它直接复现了根因（`E4 B8 AD` 分三次喂入）。

**✅ 已关闭的最大缺口（D1/D2，测试数 267 → 276）**：审批与退出码此前**零 E2E 覆盖**，
而 README 自述「bash 未沙箱化，审批是唯一防线」、退出码表被 STABILITY 列为 Semver 契约。
现在两者都有端到端覆盖，且 **D1 的关键用例带负向对照**（断言「对类别敏感」而非碰巧通过）。

**✅ 已修掉「因错误原因通过」的测试（D3）**：空转的颜色测试已重命名为与实际相符的名字，
真正的标志逻辑移入纯函数真值表单测；`rsagent()` 构造器已隔离仓库根与开发机环境；
mcp-stdio 的静默跳过已改为硬失败。

**✅ 测试缺口已全部关闭（H1 → J/K 轮，测试数 289 → 299 → 304）**：

- **`--cwd` 与 `--verbose` 的 E2E 已补齐**（H1，`91b8580`）——见 §3.14。两者各带对照：
  `--cwd` 用「哨兵只可能来自 `--cwd`」保证不空转，`--verbose` 自带阴性控件。
- **J/K 轮补上五个测试**（`1be7fdd`，299 → 304）——见 §3.21：`--anthropic` 的缺 key 分支（J1a）、
  OpenAI 的 `temperature`/`max_tokens` 写入（J2，**含反向断言**）、`tools add`/`remove` 的
  保留注释（J5，**用「旧注释还在」作判据**）。**五个都经 A/B 验证**。
- **F1**（§11）补上了核心循环的 `steer`/`follow_up`/`abort`/`is_sequential` 四个针对性测试。
- `abort` 在 **CLI/SIGINT 层**因跨平台发信号需新依赖（护栏禁止）而**合理放弃**，执行方已回读
  源码确认其行为并留作观察（见 D9）；**但在库层它已被 F1 覆盖**——这两件事不矛盾。
- **仍未覆盖**：`--no-bash`（J1b）与 `--allow-outside-cwd`（J1c）。**执行方明确选择不逐条补齐**，
  理由是 K1 的清单项已在**入口**防住这一类（新增承诺必须能说出由什么强制）——
  **这个取舍评审方接受**（J1c 评审方本就建议不做；J1b 的库层两态也已有测试）。

> **⚠️ 评审方在此处曾写过一句过头话，已被自己推翻（2026-11-27）**：H1 落地后本节曾写
> 「**至此 README/STABILITY 里承诺的顶层 flag 契约都有端到端覆盖**」。第十六轮的 CLI
> 覆盖普查（§3.16）证明**这句不成立**：`--anthropic` / `--no-bash` / `--allow-outside-cwd`
> 三个 flag 的**唯一**测试引用只是 `help_lists_the_flags()` 里那个「断言 flag 出现在 `--help` 中」
> 的数组——**它们出现在 help 里，但没有任何测试验过它们做了什么**。
> **教训与 §10 那条同源**：「覆盖了全部 flag」也是**关于全树现状的全称断言**，
> 一样会腐烂。**正确写法是陈述已覆盖的清单，而不是断言「全部」。**

**⚠️ 唯一的结构性缺口（已从「理论风险」变成「已发生」）**：`docs/*.html` 两个图解页
**不受任何门禁保护**（见 §3.15 与 ACTIONS.md §9 末）。评审方实测两页**标识符与安全语义矩阵
均准确**，但 `tool-call-journey.html` 的**散文语义已经漂移过**（**I1**：把 `Error` 与 `Aborted`
的性质说反、事件顺序画反）——**而没有任何机制会再发现同类问题**。**I1 本身已修复并核实
（`e0406bf`），但这个缺口不会因为修好一处就消失**：下一次改 `agent.rs` 时，
页面里的散文仍会无声地过期。若要补，需要的是「把 HTML 里的语义断言也变成测试」
（代价高、易脆），而非「检查符号存在」。**建议：暂不新增工作，但记为已知风险——
以后改 `agent.rs` 的错误路径或回合顺序时，记得有人要手改这两个 HTML。**

---

## 8. 值得保留的设计

1. **三层单向依赖**与"来源只在装配期存在"（D2）：循环完全不知道来源；记忆层也遵守。
2. **失败分类按代码路径而非错误文本**（D4/D14）：`CallError::{Transport, Protocol}` 在类型层
   强制调用点区分。
3. **熔断器把时间作为参数注入**：状态机可确定性测试；`BreakerReport` 用墙钟秒跨进程持久化。
   A2 的修复**保持了这一点**（探测 deadline 也在 `allows`/`effective` 里由传入的 `now` 判定），
   值得继续遵守。
4. **lint 纪律**：0 unsafe / 0 unwrap / 0 TODO / 3 个带理由的 expect；doc gate 进 CI。
5. **双语文档 + 决策日志（D1–D16）+ 可编译示例 + 图解页**。
6. **单 stdin 所有者**（后台线程 + `Recall` 枚举）解决 REPL 与审批提示抢字节；
   `write_atomic`、会话版本信封、截断尾行检测都是正确取舍。
7. **H7 的 `.env` 处理**：移除而非警告后仍生效——干净且正确的信任边界修法。
8. **A2 的克制**：探测 deadline 复用 `cooldown` 而不新增 `BreakerPolicy` 字段——修好问题
   且没扩大公开 API。这是「最小化」北星落地的正面例子。

---

## 9. 已知取舍（非缺陷）

- `bash` 不沙箱化、审批是唯一防线——已在 README 明说。
- 同进程 WASM 插件沙箱是**非目标**——理由（子进程/HTTP 边界 + 熔断器）成立。
- CLI 面向中文用户——产品决策；若要国际化，建议统一语言或做 i18n。
- `Context` 的 `chars / 4` token 估算——粗糙但有注释，符合"最小化"北星。
- 记忆层默认关闭、需显式 `--memory`——正确的 opt-in。

---

## 10. 路线图

详细任务（含改法、验收、护栏）见 **[ACTIONS.md](ACTIONS.md)**。**全部完成情况**：

- **A 组 —— ✅ 5/5**：A1 `cf67bf8` · A2 `9029cc3` · A3 `e1906b5` · A4 `ab178bc` · A5 `75eb483`
- **B 组 —— ✅ 5/5**：B1 `c427a3b` · B2 `792a768` · B3 `bd294ff` · B4 `2823117` · B5 `68f7a8a`
- **D 组 —— ✅ 9/9**：D1 `9506b4a` · D2 `d7919c2` · D3 `3270e5b` · D4 `a27c91c` ·
  D5 `0f6c562` · D7 `466515d` · D8 `a326913` · D9 `9b53edb`
- **E 组 —— ✅ 7/7**：E1 `95a6ed0` · E2 `cbaba0f` · E3 `19e81d1` · E4 `d1b22a5` ·
  E5 `efe3758` · E6/E7 `9b7fb16`
- **安全** —— RUSTSEC-2026-0592（`url` 栈溢出可 abort）`24106d4`，**由 CI 的 `audit` job 抓到**
- **C 组 —— ✅ 2/2 已决策并完成**：C1 `d632905` · C2 `9ca215a`
- **F 组 —— ✅ 2/2**：F1 `0a4ed7b` · F2 `fe411cf`
- **G 组 —— ✅ 2/2**：G1 `bb94eb4`（把封闭清单打开）· **G2 `4912b27`（删掉全称断言，只留例子）**——两者都**只改 `AGENTS.md`**
- **H 组 —— ✅ 1/1**：**H1 `91b8580`**（`--cwd` / `--verbose` 的 E2E 覆盖，+2 测试，297 → 299）
- **I 组 —— ✅ 1/1**：**I1 `e0406bf`**（`docs/tool-call-journey.html` 的两处语义错误，**只改文档**）
  ——执行方另发现并修正了 I1 未提的第三处，见 §3.15
- **J 组 —— ✅ 5/6（+ J1 部分，**全部完成并核实**；J1b / J1c 执行方明确选择不做）**：
  - **J1a ✅ `1be7fdd`**——`--anthropic` 的缺 key 分支（`the_anthropic_flag_names_its_own_env_var`，
    含**负面断言** `!stderr.contains("OPENAI_API_KEY")`）。**J1b（`--no-bash`）/ J1c
    （`--allow-outside-cwd`）未做**——执行方的理由：K1 的清单项已在**入口**防住这一类；
    **评审方接受**（J1c 评审方本就建议不做）。
  - **J2 ✅ `1be7fdd`**——OpenAI 的 `temperature` / `max_tokens`，**含我要求的反向断言**
    （`sampling_knobs_are_absent_unless_set`）。执行方还纠正了**工单本身的一处错**
    （`f32` 与 `json!(0.2)` 不相等 → 改用 `json!(0.2f32)`）。
  - **J5 ✅ `1be7fdd`**——`tools add` / `remove` 保留注释的两条**对称**测试，用「**旧注释还在**」
    作判据。**`toml_edit` 这个依赖的唯一理由现在有回归保护了。**
  - **J3 ✅ `e73670c`**——`README.md` 补上 OpenAI 那一半（**只改文档、未动代码**）。
  - **J4 ✅ `e73670c`**——`Model.reasoning` 的文档注释写明 informational（**未动代码**）。
  - **J6 ✅ `e73670c`**——原则折进 **D9**（**未新增 D17**，以免 `D1–D16` 这类范围陈述过期）。
- **K 组 —— ✅ 3/3（全部采纳并落地）+ 🆕 K3**：
  - **K1 ✅ `e73670c`**——`docs/EXTENSIBILITY.md` §8 的 PR 清单新增一条「承诺由什么强制」。
    **这是本轮的转折点**：它把 J/K 两组九条从「逐条捞水渍」变成「修漏水的原因」。
  - **K1b ✅ `e73670c`**——§8.1「不被构建验证的部分」显式清单；**我否决「符号存在测试」的
    三条理由被原样记下**。
  - **K2 ✅ `4f60c97`**——`exclude = ["tests/docs.rs"]` + CI `package` job。**经评审方独立验证
    生效**（清单 16 → 15 项；包内剩下的 `tests/cli.rs` **自足**）。执行方还证明
    **`cargo package`（含 `--no-verify`）对两个下游 crate 必然失败**，故 CI 只能用 `--list`
    ——**这纠正了评审方工单里的一句话**。
  - **🆕 K3 ⬜**——`docs/EXTENSIBILITY.md` §8.1 的表**在同一次提交里就过期了**
    （写入 `14:42:24`，关闭其中三行的测试 `14:42:17`——**测试在先、相隔 7 秒**）。
    **根因是把「结构性无法验证」（稳定）与「尚未验证」（工单）混在一张表里**。
    **建议拆表**：§8.1 只留前者，后者改指 `docs/ACTIONS.md` §8/§8.10。见 §3.21。

**🏁 A–K 组全部已完成并核实（K3 除外）**（2026-11-30，代码基线 `4f60c97`，**304 个测试**）。
**仍开着的只有三条**——**没有一条是修 bug**：**J1b / J1c**（两个 flag 的行为覆盖，
**执行方明确选择不逐条补齐**，评审方接受）、**K3**（纯文档措辞，建议拆表）。
**建议的下一步：只做 K3（约 15 分钟的文档改动，零风险）**——它同时是「两页 HTML 无门禁保护」
那条老问题的同源实例，**拆表之后这类腐烂就只剩 HTML 一处了**。

**G2 采用评审方推荐的方案 (a)**：删掉全称断言、只留例子，**未改代码**——`HealthProbe` 是
Semver 公开 API（`STABILITY.md:46`），改成 `Box` 是破坏性变更，**为一句措辞付一次 major
版本不划算**。**H1** 补上了 §7 记录的最后两个顶层 flag 的 E2E，两个测试**各带对照**
（哨兵唯一性 / 阴性控件），且执行方主动附了 A/B 证据（去掉被测行为即变红）。

**A/B/D/E 组收尾评价**：二十六项修复全部按建议落地，且**多次超出建议**（B2 精确到
`429|5xx`；B3 抓住 `.read_timeout` 与 `.timeout` 的区别；A4 用 `thinking_open` 处理换行归属；
B5 补反向测试防过度修正；D1 的关键用例带负向对照；D7 把检查做成双向；D3 把误导性的测试名
改成与事实相符并补 A/B 实测；**D5 用 `has_root()` 而非 `is_absolute()` 避开 Windows 的
`/opt/team` 陷阱**）。同时有两处**建议被有理有据地拒绝**：

1. B1 的「加日志通道」被拒（违背最小化）；
2. **E7 的「扩大 conformance 检查到来源工具」被拒——执行方指出审批/命名检查基于「名字」，
   不适用于服务端自报的工具。评审方承认这一条推荐部分有误。**

**这比机械照做更有价值**：说明执行方在按北极星与具体技术事实判断。

测试数 243 → **299**，护栏全程全过，无一次新增依赖声明或空转抽象。

> **✅ 双基线规则已自证有效（2026-11-27）**：第十三轮里**两个基线同时移动**——
> G2 只改 `AGENTS.md`（契约文档基线），H1 只改 `crates/`（代码基线）。
> **若沿用旧口径，G2 那一半仍会被漏掉**，正如 §3.13 所预言。
> 这是该规则建立后第一次真正拦截到东西——**一条流程修正的价值，要到它拦下第一个缺陷时才算兑现**。

> **⚠️ 路线图收尾时暴露的流程缺陷（2026-11-26）**：G1 的修复只改 `AGENTS.md`，
> **代码基线一动不动**——而评审方旧的基线口径正是 `crates/ .github/ deny.toml`。
> **若照旧规则执行，这一轮会报告「无改动」并跳过当时唯一的未完成项。**
> 已改为**双基线**（见 §3.13 与 [ACTIONS.md §5](ACTIONS.md)）。
> **通用教训：不要把「全树现状」写进文档**——写死计数/清单/全称断言的文档一定会腐烂
> （E5 的「230 tests」、G1 的「只在这三处」、G2 的「the sharing is real」）。
> **文档应陈述规则，而不是快照。**

> **🆕 I1 与「HTML 无门禁保护」的关系（2026-11-27）**：评审方一直把「`docs/*.html` 两页
> 不受门禁保护」列为唯一剩余的结构性观察，并注明「两页当前均经实测准确」。第十四轮的空闲
> 核查证明**这个风险已经兑现**：`tool-call-journey.html` 第 6 步的警告框把 `Error` 与 `Aborted`
> 的性质说反了，**而没有任何机制会再发现它**。腐坏的是**散文里的语义**而非标识符——
> **「检查符号存在」这类门禁永远抓不到它**。这又是上面那条教训的体现：
> **文档里凡是「描述全树或当前状态」的句子，都会腐烂；陈述规则或机制的句子则不会。**
>
> **I1 已修复并核实（`e0406bf`，只改文档）**——但**缺口本身仍在**，见 §7 末与 §3.15。

---

## 11. 六维质量审核（2026-11-26）

> 按**语法与类型正确性 / 功能正确性 / 确定性验证 / 架构合理性 / 性能效率 / 可维护性**
> 六个维度逐项实测。**结论：四个维度未发现缺陷，两个维度各发现一条待办**
> （功能正确性 **F1**、性能效率 **F2**，均已写入 [ACTIONS.md §8.5](ACTIONS.md)）。
> **两条均已于 2026-11-26 修复并核实**——下表保留原始结论，修复提交见括注。

| 维度 | 结论 | 依据 |
| --- | --- | --- |
| **语法与类型正确性** | ✅ **强** | 四道门禁全过（289 测试 / clippy 0 警告 / rustdoc 0 告警）；`unwrap_used` lint + `-D warnings` ⇒ **非测试代码 0 个 `.unwrap()`**；`expect` 仅 4 处真实代码且各带说明；**三条不变量由类型/编译强制**（`Err(String)` 靠签名、分层靠 Cargo 依赖边、文档靠 `missing_docs` + Docs job） |
| **功能正确性** | ✅ **已修复（F1 `0a4ed7b`）** | A/B/D/E 共 26 项修复全部核实；测试覆盖广（文本/工具/错误/压缩/审批/记忆/文件工具）。**但核心循环四个公开行为零测试**：`steer` / `follow_up` / `abort` / `CancelToken`；`is_sequential` 只测声明不测行为 |
| **确定性验证** | ✅ **好** | 时间**注入**而非内部读钟（`breaker` 的状态机可确定性推演）；网络测试一律 `127.0.0.1:0` **临时端口**（无固定端口冲突）；**无外部网络**（`faux` + 本地 mock server）；`stream_timeout` 有**外层 3s 兜底**（失败而非挂死），5s sleep 在**分离线程**不阻塞；临时目录按 PID 命名；测试显式 `env_remove("RSAGENT_USER_CONFIG")` |
| **架构合理性** | ✅ **强** | 分层单向**由编译器强制**（扫三个 `Cargo.toml` 全文含 dev/build 无向上边）；D2「来源只在装配期存在」成立——`Agent` 不含 `ToolSource` 概念，`HealthProbe` 是不透明闭包（D13）；`Err(String)` 的自由格式是**有意的**（D14，类别按代码路径判定而非匹配文本）；`ToolCatalog` 是唯一知道来源的地方 |
| **性能效率** | ✅ **已修复（F2 `fe411cf`）** | 压缩 **O(n) 单遍** + 廉价字符估算（不序列化）；工具查找 **O(1)** HashMap；`read_body` 有 8 MiB 上限（E2）。**但每回合 2 次同步阻塞读记忆文件**（同一文件读两遍）。每回合克隆整个 transcript（`agent.rs:284`）属**可接受取舍**——O(transcript) 但受压缩预算约束，且 provider 需要所有权 |
| **可维护性** | ✅ **好** | 生产 **12,450 行** / 测试 **8,129 行**（比 **0.65**）；0 unsafe / 0 unwrap / 0 TODO / 0 `#[allow]`；双语文档 + 决策日志 D1–D16 + 可编译示例 + 图解页；**契约文档由测试锁定**（`tests/docs.rs` 双向校验） |

### 各维度的补充说明

**语法与类型正确性**：这一维度的强度不来自「测试多」，而来自**三条不变量由编译器或门禁
强制**——它们不可能被悄悄破坏。§9 已逐条记录。

**功能正确性**：缺口集中在**核心循环自身的公开 API**。特别值得指出的是，E3/D9 里曾记录
「`abort` 无法测试，因为跨平台发 SIGINT 需要新依赖」——**那个结论只适用于 CLI/SIGINT 层**；
**在库层用 `faux` provider 完全可测，不需要任何新依赖**。此前把两层混为一谈，让这条被
合理化了。详见 F1。

**确定性验证**：没有发现 flaky 隐患。两处真实网络都用临时端口，且都有超时兜底；
时间相关的逻辑（熔断器、退避、记忆年龄）都接受时间参数或注入种子。

**架构合理性**：本项目的架构纪律是**实测过的最强项**。分层不靠约定而靠 Cargo 依赖边；
「来源只在装配期存在」在 `Agent` 的实现里可以逐行验证——循环里没有任何 `ToolSource`。

**性能效率**：没有发现算法级问题（无 O(n²)）。唯一待办是每回合的重复阻塞读（F2），
影响低但修法便宜。transcript 克隆是**有意的取舍**，不建议改——改为 `Arc<[Message]>`
会波及公开 API，换不到可测收益（护栏 #2）。

**可维护性**：测试/生产比 0.65 对系统项目而言健康。最大生产文件是 `main.rs`（**1371 行**，
CLI wiring）——偏大，但拆分一个 CLI 的接线本身也有成本，符合「最小化」取舍。
`agent.rs`（1078 行）**无内嵌测试**，其测试全在 `tests/agent_loop.rs`（1099 行）——
对一个有状态的循环而言，集成式测试比单元测试更合适，这是**合理选择**。

---

## 附录 A：复现

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked
```

Windows（本机）上若 C 依赖编译报 `D8050`：

```bash
CARGO_PROFILE_DEV_DEBUG=0 cargo test --workspace --locked
```

## 附录 B：审查覆盖与未核实项

- **已逐行阅读**：`crates/rsagent-ai/src/**`、`crates/rsagent-agent/src/**`（含 `memory.rs`）、
  `crates/rsagent/src/**`、三个 crate 的 `tests/` 与 `examples/`、CI、全部 Markdown 文档。
- **本轮已实际执行**：四道门禁（243 测试全过）、`permission()` 覆盖情况 grep 复核、
  `breaker.rs::record_success` 回读复核、H1–H7/M16/M17 的修复核实。
- **未实际执行（因只读约束，未启动网络服务/外部模型）**：真实 OpenAI/Anthropic 端点、
  真实 MCP 服务器、真实子进程挂死与双 Ctrl-C 场景。相关结论来自源码推演，已在条目中标注
  "推断"或"外部协议要求"。
