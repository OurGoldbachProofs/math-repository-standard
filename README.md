# OurGoldbachProofs 数学成果仓库规范

本规范适用于 [OurGoldbachProofs](https://github.com/OurGoldbachProofs) 的每个数学成果仓库，覆盖新成果发布和已有仓库维护。数学结果、纸面证明、Lean 证明、社区拆题和数值实验按各自证据标注状态。

| 发布项目 | 验收标准 |
| --- | --- |
| 仓库标题、About 与 Topics | 数学名称明确，简介匹配成果范围和状态，GitHub Topics 已设置。适用时填写论文、任务页或归档链接。 |
| README | 首页说明核心结论、假设、数学改进及核验状态。正文提供定理或手稿入口、证明路线、复现命令和来源。 |
| 核验与贡献 | 用可查的提交、任务、CI 和公理审计支持具体声明。给出关键贡献者、事件及精确到分钟的时区时间。 |
| 论文与归档 | 新生成论文的作者栏统一为 **OurGoldbachProofs**。个人贡献在致谢及 README 记录。公开归档链接对应实际版本。 |

## 使用 Skill

将 [skills/math-repository-standard](skills/math-repository-standard) 放入 Codex 的 `skills` 目录，然后在整理一个成果仓库时调用 `$math-repository-standard`。

- [Skill 规范](skills/math-repository-standard/SKILL.md)
- [成果 README 模板](skills/math-repository-standard/assets/README.template.md)
- [整理示例与证据记录](https://github.com/Goldbach-Proofs/binary-goldbach-chowla)
