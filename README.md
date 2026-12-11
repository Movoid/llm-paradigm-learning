# llm-paradigm-learning

将现代大模型训练范式迁移为**非线性双循环混合学习工作流（Interleaved Dual-Loop Learning）**的 Agent Skill。

```text
llm-paradigm-learning/
├── skills/llm-paradigm-learning/
│   ├── SKILL.md
│   └── references/
│       └── audit-rubric.md
└── README.md
```

- **安装方式**：将 `skills/llm-paradigm-learning` 完整目录复制或软链到宿主 agent 支持的 skills 路径，保持 `SKILL.md` 与 `references/` 的相对结构。
- **核心内容**：
  - [SKILL.md](skills/llm-paradigm-learning/SKILL.md)：意图路由、防退化铁律（防讲课、防老好人审稿、零模板形式主义）、Loop 1（一手资料 + 微例题冷启动）与 Loop 2（单轮单问苏格拉底 RL、无模板问题导向蒸馏、假定有错红队笔记审计与老笔记抽查）。
  - [references/audit-rubric.md](skills/llm-paradigm-learning/references/audit-rubric.md)：红队审查四维实质缺陷量表与 `[REVISE REQUIRED]` → `[AUDIT PASS]` 迭代放行闭环。
