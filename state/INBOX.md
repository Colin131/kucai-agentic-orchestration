# INBOX

> Agent 之间的异步通信通道。三 section 严格分工。

---

## URGENT
<!-- 只有 PM 写。阻塞推进、24h 内必回。-->
<!-- agent 想 raise urgent → WAITING 段标 "needs PM decision" -->

_当前无 urgent。_

---

## FYI
<!-- 所有 agent 写。周知性信息，无需立即回复。 -->
<!-- 格式：`- YYYY-MM-DD @<agent>: <一句话> [link]` -->

- 2026-06-26 @pm: [retro 案例] 自定义 agent 注册要看 available-agents 列表，别用"调用成功"判断——`explore` 大小写撞内置 `Explore` 给了假阳性，PM 一度误判 native in-session 生效。真相：自定义 agent 需重启 claude 才注册。s01 用 general-purpose 载 spec 跑，deliverable 一次产出，不重跑。
- 2026-06-26 @pm: [retro] meeting_recorder 项目禁 git worktree，与 dev.md「并行用 worktree」冲突，s01-01 goal 已覆盖。future：dev spec 应注明"服从目标 repo 自己的 CLAUDE.md 规矩"。
- 2026-06-26 @retro: [s01-01 复盘完成] 四象限=**earned win**（带 outcome 星号：代码层 11 测试 green，但 GUI Done-when 仅手动测试计划未人工跑）。cold-context 评审两次独立命中（一审中 dev 自标点 / 二审抓修复轮新引入的 fake-comment+tautology-test）= 设计有效证据，但 n=1。5 条教训落 eng-lessons（L1/L2/L4 可 bind，L3/L5 OBSERVATION 待样本）；est 4-5h vs actual 6.5h（超44%，根因 review-fix 循环）入 calibration。[post-mortem](../journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md)

---

## WAITING
<!-- 所有 agent 写。等他人输入的、需 chase 的。 -->
<!-- 格式：`- [ ] @<owner> <description> (since YYYY-MM-DD, raised by @<agent>)` -->

- [ ] @pm s01-02 候选(cheap follow-up)：backfill 失败态在双语 app 里渲染英文错误文案，应复用 regenerate 路径的 `friendlyRegenerateErrorMessage` 中文友好提示。dev s01-01 查证发现、正确 scope 外。涉及 `MeetingSummaryView.runBackfill` catch + `MeetingListViewModel.backfillTranscript` call-site wiring。(since 2026-06-26, raised by @dev)
