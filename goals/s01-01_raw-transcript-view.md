# Goal: 让 app 能查看（并按需生成）原始会议转录文本

## Header

- **goal_id**: `s01-01`
- **title**: 查看原始会议转录文本 + 历史会议按需回填
- **owner**: `@dev`
- **created**: 2026-06-26
- **due**: inline
- **priority**: p1
- **repo**: `/Users/kucai/Documents/GitHub/meeting_recorder`（外部产品 repo，非 orchestration repo）
- **branch**: `feat/raw-transcript-view`（已由 PM 创建，git 身份已设 Kunlin.cai+imai）
- **estimated_hours**: dev 接 task 时填

---

## Context（为什么做）

CTO 需求：meeting_recorder 现在前端只展示「录音 + 生成的会议纪要(summary)」，**用户看不到 summary 之前的原始转录全文**。要让用户能查看原始转录。

PM scoping（已独立核实，见下）发现：**这个功能在 app 里已搭了大半，只是没接通**——UI 组件、数据字段全有，唯独原始转录从没被持久化。所以这是「接线」任务，不是「造功能」。

---

## Hypotheses（`[verified]` = PM 已 grep 确认；dev 仍应在改动点复核）

- `[verified]` `Meeting.transcriptText: String?` 字段存在（`Models/Meeting.swift:10`），但在 decode 时硬编码 `= nil`（`Services/MeetingDocumentFormat.swift:400`），无任何代码路径填充它
- `[verified]` UI 已存在：`原文` 工具栏按钮（`Views/MeetingSummaryView.swift:240`）+ sheet（`:262`）+ `TranscriptView` 组件（`:604`），当前显示 `meeting.transcriptText ?? L10n.noTranscript` → 永远是"暂无转录"
- `[verified]` `LLMService.loadPersistedTranscripts()` 定义了（`Services/LLM/LLMService.swift:94`）但从没被调用——崩溃恢复机制没接完
- `[verify]` `fullTranscript` 在 `finishStreamingAndSummarize()`（约 `LLMService.swift:173`）生成后只喂给 summary，未落盘——dev 复核确认
- `[verify]` chunk `.txt` sidecar 在录制结束后被 `NotesFileManager.cleanupOrphans()` 删除（约 `:163-186`）——dev 复核
- `[verified]` `.md` 是同步到飞书 wiki 的文档（revision-ledger.json 印证）→ **所以原始转录不能塞进 `.md` body，会污染 wiki 同步文档**

---

## Done-when（验收标准，已按 GUI app + 0 测试现实化）

**功能**：

- [ ] **新录制**：录完后 `fullTranscript` 持久化到**独立文件** `<meeting-base>.transcript.md`（与 summary `.md` 同目录），并在 summary `.md` 的 frontmatter 加 `transcript: <filename>` 指针（**镜像现有 `audio:` 指针设计**）
- [ ] 打开会议 → 点「原文」→ 看到完整原始转录（从 transcript 文件 lazy-load 进 `transcriptText`）
- [ ] **历史会议按需回填**：会议有 `.m4a` 但无转录时，「原文」流程里出现「生成转录」按钮；点击 → 复用现有 Gemini 转写路径重转该会议音频 → 存成同上格式 → 显示；过程有 loading 态
- [ ] `[NO_SPEECH]` sentinel、failed-chunk 占位在展示时被妥善处理（复用 `sanitizedTranscriptLength` 同类清理；不完整时复用 `hasIncompleteTranscription` 警告）
- [ ] summary `.md` body **不被原始转录撑大**（转录在独立文件）

**验证（Implemented≠Verified 四件套，GUI 版）**：

- [ ] `xcodebuild -scheme MeetingRecorder -configuration Debug build` **编译干净**（这是本任务的核心自动验证）
- [ ] `git status` clean、`git log` 在 `feat/raw-transcript-view` 上有真实 conventional commits
- [ ] 写一份**手动测试计划**（CTO 在 Xcode Cmd+R 跑）：新录制看转录 / 历史会议回填 / 边界（空转录、NO_SPEECH、failed chunk）
- [ ] （stretch，非阻塞）若能低成本加 test target，为 transcript 持久化 round-trip（encode→decode→transcriptText 非空）加一个单测——这会顺手还掉项目"0 测试"的一点债

---

## Guardrails

### Scope

- **In scope**：新录制持久化 + 历史按需回填按钮 + 复用现有 UI 展示
- **Out of scope**（明确不做）：全量历史回填脚本、转录全文搜索、隐私 opt-in 开关、timestamp/说话人分离、转录编辑

### 架构决策（PM 已拍，dev 遵守）

- 原始转录存**独立文件 + frontmatter 指针**，**不进 `.md` body**（理由：body 同步飞书 wiki）
- 默认总是保存（无隐私开关——本期 out of scope）

### 项目规矩（meeting_recorder 自己的 CLAUDE.md，**严格遵守**）

- ❌ **绝不用 git worktree / Agent worktree isolation**（项目硬规矩——本 goal 覆盖 dev spec 里"并行用 worktree"那条；本任务单线即可）
- ✅ 在 `feat/raw-transcript-view` 单分支工作，conventional commits，body 解释 why
- ✅ build 只 Debug：`xcodebuild -scheme MeetingRecorder -configuration Debug build`
- ❌ **不要** codesign / 打 DMG / release / 写 `dist/`
- 改了 `project.yml` 要 `xcodegen generate`；entitlements 要同时在 `project.yml` inline 声明

### Stop-and-report 条件（暂停 + 写自报找 PM，不擅自扩 scope）

- 回填若需要对转写 pipeline 做**非平凡重构** → 停下报 PM
- 持久化方案撞到 blocker（如 decode 流程不支持 lazy-load）→ 停下报 PM
- 需要新增依赖 → 先问

### 允许 / 禁止

- 允许 push 远端：**no**（PM 统一 push 到 IndustrialMind-Dev/meeting_recorder）
- 允许新增依赖：**ask first**
- 只动 `/Users/kucai/Documents/GitHub/meeting_recorder` 下的文件，**绝不碰 orchestration repo**

---

## Materials（dev 必读）

- [ ] 本 goal 合同
- [ ] `meeting_recorder/CLAUDE.md`（项目规矩）
- [ ] orchestration `.claude/agents/dev.md`（你的 binding，注意 worktree 那条本次被覆盖）
- [ ] 关键文件：`Services/LLM/LLMService.swift`、`Services/MeetingDocumentFormat.swift`、`Services/NotesFileManager.swift`、`Models/Meeting.swift`、`Views/MeetingSummaryView.swift`、`ViewModels/MenuBarViewModel.swift`

---

## Self-Report（dev 完成时返回给 PM）

- actual_hours / 改了哪些文件 / `git diff --stat`
- 四件套证据：xcodebuild Debug 编译结果 / git status / git log / 手动测试计划（含边界）
- 架构落地说明：transcript 文件命名、frontmatter 指针、lazy-load 在哪触发、回填按钮接在哪
- 遇到的 surprise（尤其回填那块复用 pipeline 顺不顺）
- 建议 reviewer 重点看的部分（诚实标不确定处）
