<div align="center">

# kucai-agentic-orchestration

**一套纪律驱动的 Codex 多-agent 研发编排模板**

*A discipline-driven multi-agent software organization for Codex.*

![powered by Codex](https://img.shields.io/badge/powered%20by-Codex-111111?style=flat-square)
![team](https://img.shields.io/badge/team-6%20active%20%2B%204%20slots-4C9AFF?style=flat-square)
![discipline](https://img.shields.io/badge/process%20%E2%89%A0%20outcome-binding-2EA043?style=flat-square)
![status](https://img.shields.io/badge/v1.0--codex-draft-blue?style=flat-square)

</div>

> **想把这套编排装进另一个 Codex 项目？** 让目标项目的 Codex session 读 [BOOTSTRAP_CODEX.md](BOOTSTRAP_CODEX.md)。它是 Codex 原生安装指令，包含 `AGENTS.md`、`.codex/agents/*.toml`、binding 纪律和通电检查。

---

## 这是什么 · What is this

把一家 **AI 软件公司的研发线**收进一个 repo：

- 你是 **CTO**：提供项目背景、需求、headcount，并拍板关键选择。
- 主 Codex session 是 **PM**：读 `AGENTS.md`，拆任务、写 goal 合同、dispatch custom agents、验收证据、维护看板、向 CTO 汇报。
- `.codex/agents/*.toml` 是员工 agent：`dev` / `reviewer` / `qa` / `frontend` / `explore` / `retro`。

模板的价值不是文件结构，而是 binding 纪律：让“做完了”必须被证据证明，让评审保持独立，让复盘能改变下一轮行为。

---

## Codex 原生结构 · Native Wiring

Codex 的入口和 Claude Code 不同：

| Layer | Codex version | Purpose |
|---|---|---|
| PM 指令 | `AGENTS.md` | 项目级 PM 操作手册，Codex 启动时加载 |
| Subagent 配置 | `.codex/agents/*.toml` | Codex custom agents，每个文件一个员工 |
| Subagent 全局限制 | `.codex/config.toml` | `agents.max_threads` / `agents.max_depth` |
| Slot 草稿 | `templates/codex-slot-agents/*.toml` | 未注册员工，招聘后复制进 `.codex/agents/` |
| 运营状态 | `state/` `memory/` `journal/` `goals/` | PM 办公室与组织记忆 |

官方 Codex 规则要点：

- `AGENTS.md` 是 Codex 项目 guidance 文件。
- custom agents 是 `.codex/agents/*.toml`。
- 每个 custom agent 至少包含 `name`、`description`、`developer_instructions`。
- 可选地设置 `model`、`model_reasoning_effort`、`sandbox_mode` 等。

---

## 团队架构 · Org

```mermaid
flowchart TD
    CTO["CTO · 用户<br/>需求 · headcount · 拍板"]
    PM["PM · Codex 主 session<br/>AGENTS.md<br/>派工 · 验收 · 复盘 · 汇报"]
    CTO -->|summon| PM

    PM --> DEV["dev.toml<br/>实现 + 四件套自验"]
    PM --> FE["frontend.toml<br/>UI + 交互 + 状态完整性"]
    PM --> REV["reviewer.toml<br/>cold-context 对抗评审"]
    PM --> QA["qa.toml<br/>outcome 四类测试"]
    PM --> EXP["explore.toml<br/>只读调研"]
    PM --> RETRO["retro.toml<br/>process×outcome 复盘"]

    PM -.招聘才上岗.-> SLOTS["templates/codex-slot-agents<br/>algo / architect / devops / data"]

    style CTO fill:#D97757,color:#fff,stroke:#b85c3f
    style PM fill:#4C9AFF,color:#fff,stroke:#2f6fd1
    style SLOTS fill:#eee,color:#666,stroke:#bbb,stroke-dasharray:4 3
```

| Agent | 何时派 | 关键纪律 | Codex config |
|---|---|---|---|
| `dev` | 实现功能 / 修 bug / 写单测 | Implemented≠Verified 四件套 | `.codex/agents/dev.toml` |
| `frontend` | UI / UX / 交互状态 | a11y / responsive / error state + visual evidence | `.codex/agents/frontend.toml` |
| `reviewer` | PR / diff 评审 | cold-context、read-only、零 commit-fix | `.codex/agents/reviewer.toml` |
| `qa` | outcome 验收 | golden / edge / error / regression | `.codex/agents/qa.toml` |
| `explore` | 只读调研 | 带 source 的事实，不做推荐 | `.codex/agents/explore.toml` |
| `retro` | closed work 复盘 | process×outcome 四象限，教训翻成行为改动 | `.codex/agents/retro.toml` |

---

## 工作循环 · Workflow

```mermaid
flowchart LR
    A["CTO 需求"] --> B["goal 合同"]
    B --> C["Codex dispatch custom agent"]
    C --> D{"四件套验收"}
    D -->|证据缺| C
    D -->|证据齐| E{"reviewer<br/>cold-context"}
    E -->|reject / fixes| C
    E -->|accept| F["qa outcome<br/>when useful"]
    F --> G["branch / PR"]
    G --> H["retro"]
    H --> I["PM 向 CTO 汇报"]
    H -.教训沉淀.-> B

    style D fill:#2EA043,color:#fff,stroke:#1c7430
    style E fill:#4C9AFF,color:#fff,stroke:#2f6fd1
    style H fill:#8957e5,color:#fff,stroke:#6b3fc0
```

---

## 核心纪律 · Binding Discipline

| Discipline | Rule |
|---|---|
| Implemented is not verified | “做完了”必须有 git clean、真实 commit、测试通过、冷启动复跑证据。 |
| Process is not outcome | 复盘分开评分：好结果坏过程是 lucky，坏结果好过程是 unlucky。 |
| Cold-context review | reviewer 只读 goal + diff + source，不读 dev 的理由。 |
| Reviewer / QA never fix | 评审和测试只报告，不提交修复。 |
| Owned paths | agent 只写授权路径，越界 raise PM。 |
| n=1 does not change defaults | 单例只记 observation，不直接改默认流程。 |
| No generic lessons | 教训必须变成具体 spec/checklist/goal-template 改动。 |
| PM owns the repo process | 编排整合进我们拥有的 repo 后，本规则主导。 |

---

## 实战来源 · Validation

Claude Code 版 v1.0 已通过一次真实任务压测：给一个 macOS 录音 app 增加“查看原始转录”功能，跑通：

`explore -> dev -> reviewer -> dev -> reviewer -> dev -> PM final check -> PR -> retro`

本 Codex 版是对那条流程的原生迁移：把 `CLAUDE.md` / `.claude/agents/*.md` 改为 `AGENTS.md` / `.codex/agents/*.toml`，同时保留已经证明有效的约束：

- cold-context reviewer
- read-only reviewer/explore sandbox
- dev 四件套自证
- retro process×outcome 复盘
- reviewer 对 self-justifying comments 和 tautology tests 的强制检查

Codex 版当前状态：**structural migration complete**。下一步应在一个 scratch 项目中按 `BOOTSTRAP_CODEX.md` 做一次 outcome 验证。

---

## 快速开始 · Quick Start

```bash
git clone <this-repo>
cd kucai-agentic-orchestration
codex
```

进入 Codex 后：

1. Codex 读取 `AGENTS.md`，主 session 成为 PM。
2. PM 运行 startup SOP。
3. CTO 给一个小目标。
4. PM 写 `goals/<id>_<slug>.md`。
5. PM dispatch `.codex/agents/` 中的 custom agent。
6. PM 验收证据、调 reviewer、调 retro。

把这套装进别的项目：见 [BOOTSTRAP_CODEX.md](BOOTSTRAP_CODEX.md)。

---

## 文件结构 · Structure

```text
AGENTS.md                          # Codex PM 操作手册
BOOTSTRAP_CODEX.md                 # 安装到其他 Codex 项目的说明
.codex/
  config.toml                      # subagent 全局设置
  agents/
    dev.toml
    reviewer.toml
    explore.toml
    frontend.toml
    qa.toml
    retro.toml
templates/
  codex-slot-agents/
    algo.toml
    architect.toml
    devops.toml
    data.toml
ORG.md
memory/
state/
journal/
goals/

# Historical Claude Code version kept for reference:
CLAUDE.md
.claude/agents/*.md
BOOTSTRAP.md
```

---

## 参考 · Sources

- Codex `AGENTS.md` guidance: project instructions are loaded from `AGENTS.md` files.
- Codex custom agents: project agents live in `.codex/agents/*.toml` and define `name`, `description`, and `developer_instructions`.
- Prior internal validation: `journal/post_mortems/2026-06-26_s01-01_first-orchestration-round.md`.

---

<div align="center">

**Codex branch** · `codex/codex-orchestration-version`

*Historical Claude Code version remains in the repository for comparison.*

</div>
