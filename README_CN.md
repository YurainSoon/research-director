# Auto-Research：端到端学术研究多智能体框架

*[English](README.md) · [中文](README_CN.md)*

一个 Claude-Code 原生的学术研究全流程框架 —— 从原始 idea 到投稿论文 —— 由 **14 个专业化 agent** 和 **23 个 skill** 协同编排。研究者扮演高层导演角色；Main Agent 负责调度所有专业 agent，驱动工作持续推进。

---

## 这是什么

一个六阶段研究管线 + 四个反馈 loop。每个阶段产出下一阶段消费的 artifact；每个 loop 在失败时把工作路由回上游。Main Agent 只监控 agent-to-agent 的内部 loop，不在 loop 中间注入自己的判断。

- **Phase 0** — Ideation（Loop 1 refinement, Loop 2 stress test, 实验设置审计）
- **Phase 1** — Method Design（Architect ↔ Confirmer）
- **Phase 2** — Small-Scale Verification（Coder ↔ Fidelity Checker → run-experiment → Analyst）
- **Phase 3** — Main Experiments（完整矩阵：datasets × LLMs × baselines）
- **Phase 4** — Ablation（per-variant 归因验证 contribution bullets）
- **Phase 5** — Review（Constructive Reviewer + Adversarial Reviewer，成对）
- **Phase 6** — Writing（per-section 起草，内联 claim-evidence trace）

相邻阶段之间由 exit-check skill 把关过渡。Story Coherence Advisor 从 Phase 2 开始持续运行，审计当前证据是否仍然支撑论文计划讲的故事。

---

## 管线总览

```
用户提出原始 idea
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 0: Ideation                           │
│   Scout → Refiner → Loop 1 exit             │
│   Tester → Loop 2 exit（失败则回退）         │
│   Experiment Setup Auditor                  │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 1: Method Design                      │
│   Architect ↔ Confirmer（最多 3 轮）         │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 2: Small-Scale Verification           │
│   Coder ↔ Fidelity Checker（per module）    │
│   run-experiment（Launch → Finalize）       │
│   Analyst → rollback-depth 信号             │
│     Loop 3a：改代码                          │
│     Loop 3b：回退 spec / idea                │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 3: Main Experiments（完整矩阵）        │
│   Story Advisor 多次 checkpoint             │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 4: Ablation                           │
│   Ablation Designer → per-variant 实验      │
│   Story Advisor Context C                   │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 5: Review                             │
│   Constructive + Adversarial（成对）         │
│     Loop 4：补充实验                         │
└─────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Phase 6: Writing                            │
│   Writer（per-section，串行）                │
│   → Phase 5 Case C（论文稿审查）             │
└─────────────────────────────────────────────┘
```

**四个 loop 概述。** *Loop 1* 是 Phase 0 的 Scout ↔ Refiner idea 迭代打磨。*Loop 2* 是 Phase 0 的对抗式压力测试，失败则退回 Loop 1。*Loop 3a / Loop 3b* 是 Phase 2 的恢复链路：3a 根据 Analyst 的 code-bug 诊断只重写指定模块；3b 在失败更深时回退到 spec，甚至进一步回退到 idea。*Loop 4* 是 Phase 5 的补证环节——reviewer 指出 Fatal / Major 缺口时，Main Agent 回到 Phase 3 或 Phase 4 补实验证据。

完整管线和四个 loop 的详细描述见 [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md)（英文）。

---

## Agents（.claude/agents/）

| Agent | 职责 |
|---|---|
| `idea-developer` | 把粗糙 idea 打磨成清晰、限定范围的提案（Loop 1 / Loop 2 retreat）。 |
| `idea-pressure-tester` | 对抗式压力测试 —— 四个维度，独立反向检索。 |
| `literature-scout` | 系统文献检索：novelty 评估、反证搜集、baseline 审计。 |
| `experiment-setup-auditor` | 汇总已验证的数据集 / baseline / LLM / 可复用代码到 `EXPERIMENT_SETUP.md`。 |
| `method-architect` | 将 idea 翻译为模块化实现 spec。 |
| `spec-confirmer` | 实现前的 spec 校验 —— 完整性 / 歧义 / 双锚对齐。 |
| `code-implementer` | 一次一个模块，按 spec 写代码。 |
| `code-fidelity-checker` | 实现后的静态审计 —— 代码 vs. spec。 |
| `experiment-analyst` | 读 `result_{n}.md` → 产出 `analysis_{n}.md`（DESIGN §9 诊断类别）。 |
| `story-coherence-advisor` | 叙事连贯性审计 —— COHERENT / FRACTURED 判定 + falsifiable contribution bullets。 |
| `ablation-designer` | 每条可用 contribution bullet 一个 variant；可证伪的预测。 |
| `reviewer-constructive` | 可修复缺口的投稿前审稿；每条 concern 都带路由提示。 |
| `reviewer-adversarial` | 对抗式审稿；锁定最强攻击点；不提修复建议。 |
| `writer` | 按节起草论文；内联 claim-evidence trace；覆盖 reviewer 的 Writer-level concern。 |

## Skills（.claude/skills/）

23 个编排 skill，按功能分组：

- **会话管理：** `session-start`, `session-end`
- **Loop 1 / Loop 2：** `loop1-ideation-pipeline`, `loop1-exit-check`, `loop2-stress-test`, `loop2-exit-check`
- **实验设置：** `experiment-setup-pipeline`, `experiment-setup-exit-check`
- **Phase 1 / 2：** `phase1-method-design`, `phase1-exit-check`, `phase2-implementation`, `phase2-exit-check`, `run-experiment`
- **Phase 3 / 4：** `phase3-main-experiment`, `phase3-exit-check`, `phase4-ablation`, `phase4-exit-check`
- **Phase 5 / 6：** `phase5-review`, `phase5-exit-check`, `phase6-writing`, `phase6-exit-check`
- **元工具：** `create-agent`, `skill-creator`

---

## 文件组织

详见 [`file_organization_structure.md`](file_organization_structure.md)。简版：

```
project_root/
├── .claude/
│   ├── agents/              # 14 个 agent 定义
│   └── skills/              # 23 个编排 skill
├── PROJECT_STATE.md         # 会话状态（每次 session-end 覆盖）
├── PROJECT_OVERVIEW.md      # 管线 + loop 的规范文档
├── file_organization_structure.md
├── phase_0_ideation/        # 首次使用时创建
├── phase_1_design/
├── phase_2_verification/
├── phase_3_main_experiment/
├── phase_4_ablation/
├── phase_5_review/
└── phase_6_writing/
```

---

## 快速开始

1. 先装 [Claude Code](https://docs.claude.com/en/docs/claude-code)（如尚未安装）。
2. clone 本仓库，`cd` 进入项目目录。
3. 配置你的执行环境。`run-experiment` 期望你的环境能够：(a) 执行 Runner 的 invocation command；(b) 把 stdout+stderr 捕获到 `phase_2_verification/results/log_{n}.txt`；(c) 进程退出时写一个 sentinel `log_{n}.done`；(d) 以 detached 方式运行，会话结束不会杀掉进程。本地 Python、远端 SSH（可选配 SSHFS mount）、SLURM、Docker 容器都已覆盖。把 [`CLAUDE.md.example`](CLAUDE.md.example) 拷贝为 `CLAUDE.md`，挑选匹配你环境的 backend 片段，填入占位符即可。
4. 在 Claude Code 中打开项目，输入 `start session`。`session-start` skill 会读 `PROJECT_STATE.md` 恢复上下文。
5. 给出你的研究 idea 作为起点，让 Main Agent 驱动 Loop 1。

每个阶段的详细预期，见 [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md)。

---

## 当前状态

框架结构完整 —— Phase 0–6 所有模块都已建好（`.claude/skills/` + `.claude/agents/`）—— 但尚未针对真实研究 idea 跑过完整端到端流程。见下方 TODO #3。

---

## TODO

1. **Composability 重构。** 当前管线耦合较紧；想单独跑一段子链（例如 `idea-pressure-tester` → `story-coherence-advisor` → `reviewer-adversarial`）需要完整的上游 artifact 树。目标方向是把每个 agent 和 skill 改造成：(a) 抽象的输入契约 + 路径由 invocation brief 注入；(b) 上游 artifact 缺失时的 minimal-input 降级模式；(c) 预组合的短链 skill（比如假设中的 `lite-review`）。

2. **Execution backend 抽象。** `run-experiment` 已经定义了四点执行契约，但还没有一个配置层用于选择 backend。未来的 `execution.yaml` + `execution_backends/` 层应该让用户声明一次自己的 backend（local / remote SSH / SLURM / container），所有 skill 直接读配置，不再即席拼装。

3. **端到端 demo。** 框架已经设计和搭建完成，但尚未针对真实研究 idea 跑过完整端到端流程。需要一个小而可行的 idea 作为参考实例，既用来验证管线的实际行为，也给外部读者一个具体的样板。*这是目前影响外部采用的最高优先级缺口。*

4. **论文插图生成。** 框架目前不支持自动生成论文插图 —— 主实验结果图、架构图、定性样例等。Writer 只产出文字 + 内联 claim-evidence trace，插图仍需在 Phase 6 之后手动处理。

5. **跨平台适配层** *（可选，优先级较低）*。当前 agent 和 skill 定义是 Claude Code 原生的。移植到 Codex、openclaw 或其他 agent harness 需要针对 agent frontmatter、skill schema、工具原语写一层显式适配。

---

## License

MIT —— 详见 [`LICENSE`](LICENSE)。

---

## 致谢

本框架的设计受到了围绕 Claude Code skill / agent 体系的 agent-驱动研究工具这一整波工作的启发。Claude Code 及其 agent / skill 模型由 [Anthropic](https://docs.claude.com/en/docs/claude-code) 开发。
