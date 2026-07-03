# Engineering Lessons

> retro 写。每条教训必须翻译成具体行为改变（无平话）。append-only，最新在上。

格式（每条按下面 4 行写）：

- **YYYY-MM-DD** — `<一句话教训>`
- **Source**: `<post-mortem link>`
- **Pattern**: `<observed N times | 第一次>`
- **Behavior change**: `<具体到哪个 spec / SOP 的哪一行 改成什么>` (status: `draft | adopted | reverted`)

---

- **2026-06-26** — `目标 repo 自己的 CLAUDE.md/CONTRIBUTING 硬规矩优先于本团队 dev spec（如 worktree 政策冲突时服从目标 repo）`
- **Source**: [post-mortem 2026-06-26_s01-01](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md) (L1)
- **Pattern**: `第一次`（但是已知硬约束优先级，非技术押注，可直接 bind）
- **Behavior change**: `dev.md` §2 worktree 那条末尾加：「目标 repo CLAUDE.md 规矩优先，禁 worktree 就服从，本条仅在目标 repo 不反对时适用」 (status: `draft`)

- **2026-06-26** — `验证自定义 agent 已注册要看 available-subagent-types 列表，不靠"调用成功"判断——名字撞内置（explore↔Explore）会假阳性`
- **Source**: [post-mortem 2026-06-26_s01-01](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md) (L2) + [decision native_agent_wiring](../journal/decisions/2026-06-26_native_agent_wiring.md)
- **Pattern**: `第一次`（方法瑕疵非技术押注，可 bind）
- **Behavior change**: `CLAUDE.md`「启动 SOP」加第 5 步「看 available subagent_types 列表确认 6 个自定义 agent 在线，新建/改 agent 后需重启 claude」——CLAUDE.md 由 CTO+PM 维护，retro 仅建议 (status: `draft`, owner=PM)

- **2026-06-26** — `修复轮不是单调减 bug——本轮 fix 新引入 2 个 major；触碰新并发原语/全局可变状态/锁时尤其`
- **Source**: [post-mortem 2026-06-26_s01-01](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md) (L3)
- **Pattern**: `第一次 (n=1，OBSERVATION，不改默认流程)`——攒到 ≥2 例同方向才考虑升级
- **Behavior change**: `reviewer.md` §2 `accept-with-fixes` 处加触发条件：「fix 若新增并发/全局可变状态/锁，或 dev 自标存疑 → 标 `accept-with-fixes (re-review recommended)` 提示 PM 一次有界复审」（例外触发，非默认都二审，避免对冲省 round-trip 设计） (status: `draft`)

- **2026-06-26** — `reviewer 必查两类 plausible-but-wrong：self-justifying doc-comment（注释自称"安全/main-only"掩盖真 data race）+ tautology test（自己 strip 自己，被测物 fork 也不会红）`
- **Source**: [post-mortem 2026-06-26_s01-01](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md) (L4)——二审两个 major 同根因：同源模型 self-preference bias 以"看似严谨的论证/测试"形态显形（reviewer.md:10 存在前提的具体显形）
- **Pattern**: `第一次`（把抽象 bias 落成可命名 checklist 项是纯增益，可 bind）
- **Behavior change**: `reviewer.md` §4 `findings` 后加对抗清单：(a) 注释自称"安全/线程安全/main-only"→ 独立验证不变量真成立，不被注释说服；(b) 追问"被测代码 fork 实现这测试会变红吗"，不会红=tautology 无效测试 (status: `draft`)

- **2026-06-26** — `GUI(macOS) app 的 outcome 验证有结构性盲区：qa 工具集无 computer-use，不能驱动 GUI 点击，最核心用户可见 Done-when 只能落"手动测试计划"等人工执行`
- **Source**: [post-mortem 2026-06-26_s01-01](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md) (L5)
- **Pattern**: `第一次 (n=1，能力缺口，不单方造岗)`
- **Behavior change**: 建议 PM/CTO 选——A（推荐，低成本）: `goals/GOAL_TEMPLATE.md` 对 GUI app 把 Done-when 拆成「自动可验证」+「需人工执行手动测试计划」两栏，board 标"手动验证待 CTO"直到跑完才算真 done（制度化本轮已有做法）；B（留 slot 候选，等 ≥2 GUI 项目）: 评估 `qa-gui` 变体配 computer-use，需 CTO 批权限 (status: `draft`, owner=PM/CTO)
