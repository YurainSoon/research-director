project_root/
├── PROJECT_STATE.md            # 每次会话开始必读，结束必更新
├── CLAUDE.md                  # 主 agent 强制规则，禁止行为写在这里

├── _logs/                     # 跨阶段全局日志，永不删除
│   ├── decision_log.md        # 所有关键决策 + 理由
│   ├── hypothesis_evolution.md# 假设演化链，每次转向都记录
│   └── agent_call_log.md      # 调用了哪个 agent、传入什么、输出在哪

├── phase_0_ideation/          # 想法阶段
│   ├── ideas/
│   │   └── idea_v{n}.md       # 每次迭代一个版本
│   ├── literature/
│   │   └── scout_report_{n}.md# literature-scout 输出，可多份
│   ├── stress_test/
│   │   ├── tester_report_{n}.md    # idea-pressure-tester 攻击报告
│   │   ├── tester_literature_{n}.md# 对抗性文献搜索结果（含 hooks）
│   │   └── override_note.md        # 仅在用户选择强行通过时写入
│   ├── experiment_setup/      # Experimental Setup Module 输出（Phase 0 → Phase 1 桥接）
│   │   ├── EXPERIMENT_SETUP.md     # experiment-setup-auditor 输出，单一活档，每次审计覆写
│   │   └── abandon_note.md         # 仅在用户选择 (d) Abandon 时写入
│   └── PHASE_0_SUMMARY.md     # 阶段出口文件，进入 phase_1 的通行证

├── phase_1_design/            # 方法设计阶段（Architect ↔ Confirmer loop）
│   ├── method_design_v{n}.md  # method-architect 输出，核心参照文档；每轮一个版本
│   ├── confirmer_report_{n}.md# spec-confirmer 输出，编号与 method_design_v{n} 对齐
│   ├── abandon_note.md        # 仅在用户选择 (e) Abandon 时写入
│   ├── literature/
│   │   └── scout_report_{n}.md# 针对具体方法的文献补充（Phase 1 可选）
│   ├── story_check_{n}.md     # story-coherence-advisor 输出（Phase 3 之后才会写入）
│   ├── review_pre_{n}.md      # reviewer 前置审查
│   └── PHASE_1_SUMMARY.md     # 阶段出口文件

├── phase_2_verification/      # 小规模验证实验
│   ├── code/
│   │   └── {module_name}/     # code-implementer 写的代码，按模块隔离
│   │       ├── {module_name}.py  # 主源文件，入口点文档化 spec 的 I/O
│   │       ├── smoke_test.py     # 最小 smoke test；Coder 不执行，仅产出
│   │       └── README.md         # 模块摘要 + 修订轮的 Revision Note；
│   │                             # 若本模块是 Runner（spec §Modules 最后一个），
│   │                             # 额外含 `## Invocation Command` fenced block —
│   │                             # run-experiment 会 verbatim 读取该命令
│   ├── fidelity/
│   │   └── fidelity_{module}_v{r}.md # code-fidelity-checker 输出；每轮一份
│   ├── abandon_note.md        # 仅在用户选择 (f) Abandon 时写入
│   ├── results/
│   │   ├── result_{n}.md      # run-experiment 写入；Launch 写 status=RUNNING，
│   │   │                      # Finalize 更新为 COMPLETE 或 FAILED
│   │   ├── log_{n}.txt        # 远端进程经 tee 写入，SSHFS 下本地同路径可见；
│   │   │                      # Analyst 从此提取 metric key 值
│   │   └── log_{n}.done       # 进程退出时写入的 sentinel，单行 EXIT_CODE=<k>；
│   │                          # session-start 的 check 命令读此文件判断完成
│   ├── analysis/
│   │   └── analysis_{n}.md    # experiment-analyst 输出：诊断 + severity +
│   │                          # dominant rollback depth（Low/Medium/High/Critical）；
│   │                          # 不含路由决策（路由由 Main Agent 读 exit-check 的
│   │                          # 建议表后决定）
│   └── PHASE_2_SUMMARY.md     # 阶段出口文件

├── phase_3_main_experiment/   # 主实验阶段
│   ├── specs/
│   │   └── framework_v{n}.md  # 完整框架规格，method-architect 输出
│   ├── code/
│   │   └── {module_name}/
│   ├── fidelity/
│   ├── results/
│   ├── analysis/
│   ├── story_checks/          # 主实验期间定期检查叙事
│   └── PHASE_3_SUMMARY.md

├── phase_4_ablation/          # 消融实验（与 phase_3 同阶段）
│   ├── ablation_plan_v{n}.md  # ablation-designer 输出
│   ├── code/
│   ├── results/
│   ├── analysis/
│   └── PHASE_4_SUMMARY.md

├── phase_5_review/            # 整体审查
│   ├── review_constructive_{n}.md
│   ├── review_adversarial_{n}.md
│   └── PHASE_5_SUMMARY.md

└── phase_6_writing/           # 写作阶段
    ├── drafts/
    │   └── paper_v{n}.tex / .md
    └── reviews/
        └── review_{n}.md      # Loop 4 的审稿意见
