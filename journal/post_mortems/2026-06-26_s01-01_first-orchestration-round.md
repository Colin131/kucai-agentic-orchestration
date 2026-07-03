# Post-mortem: s01-01 — first full-pipeline orchestration round (raw transcript view)

- **date**: 2026-06-26
- **author**: @retro
- **target**: s01-01 / PR https://github.com/IndustrialMind-Dev/meeting_recorder/pull/1 (branch `feat/raw-transcript-view` @ `5e8303d`)
- **event_type**: `closed_pr`

> Scope note: this is the **first post-mortem in the repo** (`journal/post_mortems/` had only template + README). Every "pattern" below is therefore **n=1**. Per binding rule #4 I explicitly tag each finding as **OBSERVATION** (record, wait for samples) vs **CHANGE-DEFAULT** (safe to bind now because it's a known-good external constraint or a clarification, not a directional bet on n=1).

---

## 1. 事件

第一个真实任务全链路：把 meeting_recorder「查看原始转录」从 80% 已搭的 UI 接通持久化，走 scope→dev→review→fix→re-review→fix→PM 终验→PR，9 commit / +1096 −38 行 / 11 测试 green，PR 开出，**GUI 行为验证（手动测试计划）尚未人工执行**。

## 2. 决策时的信息集 vs 现在的信息

- **当时知道**（决策日 2026-06-26，已 grep 核实，见 goal Hypotheses 段）:
  - `transcriptText` 字段在、decode 硬编码 `=nil`、UI（原文按钮/sheet/TranscriptView）全在、`loadPersistedTranscripts()` 定义但从没被调用 → 推断"接线 ≠ 造功能"
  - `.md` body 同步飞书 wiki（revision-ledger 印证）→ 转录不能塞进 body
  - meeting_recorder 自己 CLAUDE.md 禁 worktree
  - 项目 0 测试、GUI macOS app
- **当时不知道**:
  - native 自定义 agent **本 session 不热加载**——`subagent_type: explore` 调用成功是**大小写撞内置 `Explore` 的假阳性**（决策日才在 cold-start 暴露，见 `journal/decisions/2026-06-26_native_agent_wiring.md`）
  - dev 修复轮会**引入两个新 major**（fake "main-only" doc-comment 实为 data race；tautology 测试）
  - backfill 复用现有 Gemini 转写 pipeline 的细节坑（suppression window 在 seconds-to-minutes 的 transcribe 前 arm 会失效）
- **这个差距是否可避免**? **部分 yes**:
  - native-wiring 假阳性 **yes 可避免**——根因是用"调用成功"代替"看 available-agents 列表"判断注册。这是**方法瑕疵**，不是不可知的 edge case → 进 spec。
  - 修复轮引入新 major：**部分 no**。决策日 dev 不可能预知 OSAllocatedUnfairLock 才是对的；但"给并发改动写 self-justifying 安全注释 + 自己验自己的测试"是**可被对抗审查捕获的结构性盲点**，cold review 确实捕获了 → 这是流程**起作用**的证据，不是流程失败。

## 3. 预测 vs 实际

- **estimated_hours**: 4-5h / **actual_hours**: ~6.5h（超 ~30-40%）
- **预期 outcome**: 接线类小任务，一审 accept-with-fixes 收尾 / **实际 outcome**: 三轮 dev（实现 ~4h + 修复 ~1.5h + 收尾 ~1h）、两轮 review、PR 开出但 **GUI Done-when 未人工验证**
- **路径形状**: `先卡后通`——不是 smooth。两轮未预期的 review→fix 循环是超时主因（**不是** scoping 错、**不是** 架构返工；架构决策从头守住）。

## 4. Process × Outcome 四象限分类

|  | Outcome ✓ | Outcome ✗ |
|---|---|---|
| Process ✓ | **earned win** | unlucky |
| Process ✗ | lucky | earned loss |

**本次：`earned win`（但带一个诚实的 outcome 星号）+ 理由**

我独立判断，**同意 PM 预判 earned win**，但理由要精确，不是橡皮图章：

**为什么 Process ✓（强）**：
1. **scoping 把 build 降级成 wire** 是这轮最高杠杆的动作——explore 先调研、grep 核实 6 条 hypothesis、避免从零造已存在的 UI。这是 process 而非运气：信息是主动挖来的。
2. **cold-context 评审真的独立起作用**（详见 §5）——一审独立命中 dev 自标的 2 个不确定点；二审抓出修复轮**新引入**的 2 个 major。这正是该角色存在的理由被兑现。
3. **bounded escalation 判断成熟**：PM 没机械走"accept-with-fixes 不复审"，因 dev 引入新并发全局 + 自己存疑 → 触发**有界**二审；二审又出 2 major 后开**最后一轮**并**预先承诺不三审**。既没有教条放行，也没有无限 review 死循环。
4. dev 纪律可圈：主动加首个测试 target（还"0 测试"债）、正确 scope-out 发现的双语 bug（→ s01-02 候选，没擅自扩 scope）、有理有据**反驳 reviewer 一个错误假设**（m2 chunk 目录结构，`07e5cb8` commit body 明写）。
5. 估时诚实（没 lowball 讨好），超时来自真实的 review 循环而非谎报。

**为什么 Outcome 带星号（不是满分 ✓，但够格 ✓ 这一格）**：
- 自动可验证部分**真green**：我冷读 `5e8303d` diff + git log 确认 9 commit 真实、+1096 −38、11 测试、final fix 含真锁 + 真测试。
- **但 goal 最核心的用户可见 Done-when（点原文看转录 / 历史回填 / 边界展示）只有"手动测试计划"，尚未人工执行**（outcome 限制：GUI macOS app，qa 工具集无 computer-use 不能驱动 GUI 点击）。严格讲，**outcome 此刻是"代码层已交付、产品层未验证"**。
- 判定：仍归 **earned win** 而非 unlucky——因为(a)所有团队能力范围内的验证都做了且 green；(b)未验证部分是**已知的、被显式记录的工具缺口**，不是被忽略的盲点；(c)process 的质量不依赖 GUI 验证结果。**但这个星号本身是本轮最重要的 calibration 信号**：我们的"done"目前对 GUI app 是带折扣的，必须在 §7 落成 spec/能力缺口，否则下次会假装 GUI app 也能 fully verify。

**拒绝的误判**：若只看"PR 开出了 → earned win 满分"= 系统提示 §1 明禁的"上线了→好决定"塌缩。我保留 outcome 星号正是为了不塌缩。

## 5. Process 评分

- **派工 goal 写得清吗？** ✓ 强。Hypotheses 段把每条假设标 `[verified]/[verify]` 并给 `file:line`、架构决策 PM 预拍（sidecar + frontmatter 指针，不进 .md body）、Done-when 按 "GUI app + 0 测试" 现实化、Stop-and-report 条件明列。这是 reviewer/retro 能独立判断的合同质量。
- **dev 四件套跑了吗？** ✓（GUI 变体）。xcodebuild Debug 编译、git status clean、git log 真实 conventional commits、11 测试。第四件"独立冷启动 happy path"对 GUI 部分**降级为手动测试计划**——是工具缺口不是失职。**亮点**：收尾轮 dev 主动 **fault-injection 证伪**新测试不是又一个 tautology，这是 four-piece 精神的正确内化。
- **reviewer cold-context 严守吗？** ✓ 这是本轮最强信号。PM **故意没把 dev 顾虑喂给 reviewer**，一审 reviewer 仍**独立命中 dev 自标的 2 个点**（FileWatcher 竞态 / sentinel 重复）；二审又抓出修复轮引入的 2 个 plausible-but-wrong（fake doc-comment data race + tautology test）。reviewer 工具层无 Edit/Write，结构上不能下场改 → 守住了对抗性。
- **该 raise PM 的有 raise 吗？** ✓。dev 发现双语错误文案 bug → 正确判 scope 外、raise 成 s01-02 候选（INBOX WAITING 段在）、没擅自扩。worktree 冲突 goal 里显式覆盖而非默默违反。

**Process 唯一真瑕疵**：native-agent 注册的假阳性判断（用"调用成功"代替"看列表"）——但这发生在 s01-01 dispatch **之前**的 wiring 阶段，已独立记 decision + INBOX，且因 CTO 重启后真生效、本任务实际用 general-purpose 载 spec 一次产出，**未对 s01-01 交付造成损害**。计为方法教训，不扣 s01-01 的 process 象限。

## 6. Outcome 评分

- **Done-when 是否全 check？** **部分**。代码/架构类全中：sidecar `<base>.transcript.md` + frontmatter 指针（`d2657ed`）、lazy-load + 回填按钮（`1a23ade`）、noise marker 单一来源 + blank-run collapse（`bc096cf`）、编译干净、真实 commit、加了测试 target。**用户可见行为类（点原文/回填/边界展示）= 未人工跑手动测试计划 → 未 check**。
- **用户反馈 / 回归 / 监控信号？** 无（PR 刚开、CTO 未 Cmd+R 跑手动计划）。**无 E2E harness、qa 不能驱动 macOS GUI** = 本轮 outcome 验证的硬天花板。
- **回归风险点（供 CTO 手动测试时重点看）**：data race 修复用 `OSAllocatedUnfairLock`（macOS 13+，锁同步获取以保时序契约）、backfill suppression window 时序、splitAudio 部分 chunk 清理——这三处都是 plausible-but-wrong 改对后的点，最值得人眼复看。

## 7. 模式教训（翻译成具体行为改变，不要平话）

> 每条标 OBSERVATION / CHANGE-DEFAULT。n=1 的方向性技术结论一律 OBSERVATION。

### L1 — [CHANGE-DEFAULT] 服从目标 repo 自己的 CLAUDE.md（与本 spec 冲突时目标 repo 优先）
- **教训**: dev.md:25-27「并行用 git worktree」与 meeting_recorder CLAUDE.md「硬禁 worktree」冲突，靠 goal 临时覆盖才没违规。这不是技术押注，是**已知的硬约束优先级**问题 → 可直接 bind。
- **行为改变**: 在 `dev.md` §2 worktree 那条**末尾**追加一句：「⚠️ 目标 repo 自己的 CLAUDE.md / CONTRIBUTING 规矩**优先于本 spec**——若目标 repo 禁 worktree（或有别的硬规矩），服从它，不用 worktree；本条仅在目标 repo 不反对时适用。」（status: draft → 待 PM 采纳）

### L2 — [CHANGE-DEFAULT] 验证自定义 agent 注册看 available-agents 列表，不靠"调用成功"
- **教训**: `subagent_type: explore` 调用成功是**大小写撞内置 `Explore` 的假阳性**，PM 一度误判 native in-session 生效。"调用成功 ⇒ 已注册"是错误推断；名字撞内置会假阳性。这是**方法**不是技术押注 → 可 bind。
- **行为改变（落点判断）**: 进 **`CLAUDE.md`（PM 启动 SOP）**而非 team-operating-model——因为它是 **PM 的操作动作**（每次 summon 时验证 agent 在线），不是全员哲学。在 CLAUDE.md「启动 SOP」段加第 5 步：「**验证子 agent 已注册**：看 available subagent_types 列表里 6 个自定义 agent 在不在（**不是**靠成功调用判断——名字撞内置 `Explore` 等会假阳性）；新建/改 agent 文件后需重启 claude 才注册。」（status: draft → CLAUDE.md 由 CTO+PM 维护，我只建议，PM 拍）

### L3 — [OBSERVATION, n=1] 修复轮引入新 major 的概率不可忽略 → 修复轮触碰新并发/全局状态时该聚焦复审
- **教训**: 修复轮**新引入**了 2 个 major（这是一审时**不存在**的问题）。模式：fix 不是单调减 bug，引入并发/全局状态（WatcherSuppression 全局 + 新锁）时尤其。本轮 PM 的 bounded re-review 正确接住了。
- **为什么是 OBSERVATION 不是 CHANGE-DEFAULT**: "修复轮引入新 bug" n=1。**不能**据此改默认成"每个 accept-with-fixes 都强制二审"——那会和 reviewer.md:25「dev 改完不再 round-trip」的省 round-trip 设计对冲，且 1 例不足以推翻。**记录 + 设触发条件**即可。
- **行为改变（轻量、不改默认流程）**: 在 `reviewer.md` §2 verdict 协议 `accept-with-fixes` 定义处加一句**触发条件提示**（不改默认）：「若 fix 必须**新增并发原语 / 全局可变状态 / 锁**，或 dev 在自报里**自标存疑**，verdict 标 `accept-with-fixes (re-review recommended)`，提示 PM 做**一次有界**复审——这是例外触发，不是把默认改成都二审。」(status: draft) ＋ 等再攒 ≥2 例同方向才考虑升级为更强规则。

### L4 — [CHANGE-DEFAULT] reviewer 显式警惕两类 plausible-but-wrong：self-justifying doc-comment 和 tautology test
- **教训**: 二审抓的两个 major 是同一根因的两面——**dev（和 reviewer 同源模型）会生产"读起来对、实际错"的产物**：
  - MAJ-1 **self-justifying doc-comment**：给 `WatcherSuppression.suppressUntil` 写"only ever read/written on the main queue, 普通存储属性足够"——实则 `stopRecording` await 后在**后台 continuation** 写，是真 data race（`5e8303d` 已改真话 + 上 `OSAllocatedUnfairLock`）。注释为自己背书，掩盖了 race。
  - MAJ-2 **tautology test**：`testGuardUsesCanonicalMarkerSource` **自己 strip 自己**（用 canonical stripper 去 strip canonical list），guard 侧 fork 也不会 fail——绿得毫无信息量（`5e8303d` 改为调真 `service.sanitizedTranscriptLength(allMarkers)`，guard fork 现在会红）。
  - 根因：**同源模型的 self-preference bias 会以"看似严谨的论证/测试"形态出现**，比单纯漏写更隐蔽——这正是 reviewer.md:10 已声明的存在前提的**具体显形**，把抽象 bias 落成两个可命名的 checklist 项是纯增益，不是方向押注 → 可 bind。
- **行为改变**: 在 `reviewer.md` §4「输出固定结构」的 `findings` 后，加一条**对抗清单**：「**额外必查两类 plausible-but-wrong**：(a) **self-justifying comment**——doc/注释自称"安全/线程安全/main-only"时，**独立验证该不变量真成立**（追写者实际在哪个线程/上下文跑），不被注释说服；(b) **tautology / self-verifying test**——测试是否**只验证了它自己内联的逻辑**（自己 strip 自己 / mock 即被测物）？追问"如果被测代码 fork 了实现，这个测试会变红吗"，不会红 = 无效测试。」(status: draft)

### L5 — [OBSERVATION → 能力缺口] GUI app 的 outcome 验证：qa 无 computer-use 驱动 macOS GUI
- **教训**: qa agent 工具集（Read/Edit/Write/Bash/Grep/Glob）**无法驱动 macOS GUI 点击**，本任务最核心的用户可见 Done-when 只能落"手动测试计划"等 CTO Cmd+R 跑。这是 §6 outcome 折扣的根因，也是模板对"GUI app 类项目"的**结构性 outcome 盲区**。
- **为什么不立刻 CHANGE-DEFAULT 造 qa 变体**: n=1，且引入 computer-use 驱动是不小的能力/安全决策（系统里确有 computer-use MCP，但给 qa 配它涉及权限与稳定性）。**先记缺口 + 给 PM 两个候选**，由 CTO 拍，不在 retro 单方造岗。
- **行为改变（建议，非直接改 spec）**:
  - 给 PM/CTO 的**决策候选 A**: 接受 **human-in-loop** 为 GUI app 的 outcome 验证默认——goal 的 Done-when 对 GUI app **显式拆成"自动可验证（编译/单测/逻辑 round-trip）"+"需人工执行的手动测试计划"两栏**，并在 board 标 "GUI 手动验证待 CTO" 直到跑完才算真 done（本轮 board 已经这么标了，把它**制度化进 goal 模板**）。
  - **决策候选 B**: 评估给 qa 一个 **`qa-gui` slot 变体**配 computer-use（screenshot + click），驱动 macOS GUI 跑 golden/edge/error——但这要 CTO 批权限 + 攒到 ≥2 个 GUI 项目证明值得。
  - 我的建议：**先 A（低成本、马上能做、制度化已有做法），B 留作 slot 候选等样本**。落点：A 改 `goals/GOAL_TEMPLATE.md`（PM owned，我建议）。

## 8. Calibration delta

- **estimated / actual hours**: s01-01 est **4-5h**（取中点 4.5h）vs actual **~6.5h** → 超 **~44%**。**根因归类：review-fix 循环（两轮未预期），非 scoping/架构误判**。记一条 datapoint，并打标 `cause: unplanned_review_fix_cycles`。**n=1，不足以调整 PM 估时系数**——但留下一个待验证 hypothesis：「接线类任务若触碰并发/全局状态，按 review-fix 循环加 buffer」，等 ≥3 个同类样本再决定是否成默认。
- **severity / outcome 对照**: 本轮无 qa outcome（GUI 不可自动测），reviewer severity ↔ qa outcome 这条暂无可配对 datapoint；只记 reviewer 维度：一审 2 major（dev 自标点）+ 二审 2 major（修复轮新引入），**4 个 major 全部 fix，0 blocker，0 逃逸到 PM 终验之后**（PM 冷启动复看 fix diff 两标记点确认）。
- last_updated → 2026-06-26。
