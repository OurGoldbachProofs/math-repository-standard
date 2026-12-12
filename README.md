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

## 案例仓库

**`Goldbach-Proofs/binary-goldbach-chowla`** 展示了如何发布一项 Lean 形式化成果。首页说明二元 Corrádi–Kátai 猜想的原陈述、全整数结论和偶数目标上的定量改进，并列明随附的 Dirichlet GRH 依赖。贡献记录把提交者、时间和 CI 链接对应到具体定理。[案例仓库及 README](https://github.com/Goldbach-Proofs/binary-goldbach-chowla)

复现时可从 `Results.lean` 找到顶层定理，从 `Audit.lean` 查看命题与公理审计，再通过版本 DOI 定位已公开的源码包。[定理入口](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Results.lean) · [审计入口](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Audit.lean) · [Zenodo 软件归档](https://doi.org/10.5281/zenodo.24971842)
