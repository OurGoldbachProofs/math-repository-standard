# OurGoldbachProofs 数学成果仓库规范

本规范适用于 [OurGoldbachProofs](https://github.com/OurGoldbachProofs) 的每个数学成果仓库，覆盖新成果发布和已有仓库维护。数学结果、纸面证明、Lean 证明、社区拆题和数值实验按各自证据标注状态。

| 发布项目 | 验收标准 |
| --- | --- |
| 原创筛选 | 先查 GitHub 和预印本，再比对命题、条件及首次公开时间。检索未发现更早同范围完整解答时可按原创成果收录，公开说明检索范围及先例。 |
| 归档位置 | 孙智伟猜想归入[专门合集](https://github.com/OurGoldbachProofs/zhi-wei-sun-conjectures)。其他成果先查已有专题，避免重复建仓。 |
| 仓库标题、About 与 Topics | About 直接说明解决了什么猜想、证明了什么结论及适用条件。设置并核对 Homepage 和 Topics。 |
| README | 首页展示数学问题、结论、方法、论文与贡献者。编译报告和复现命令统一放在 `VERIFICATION.md`，首页只留复现链接。 |
| 核验与贡献 | 用可查的提交、任务、CI 和公理审计支持具体声明。给出关键贡献者、事件及精确到分钟的时区时间。 |
| 论文与归档 | 新生成论文的作者栏统一为 **OurGoldbachProofs**。个人贡献在致谢及 README 记录。提供 PDF、LaTeX 和 arXiv 源码包。 |

## 使用 Skill

将 [math-repository-standard](skills/math-repository-standard) 整个目录复制到工作区的 `.agents/skills/` 下，保留模板和代理配置。整理数学成果时调用 `$math-repository-standard`。

- [Skill 规范](skills/math-repository-standard/SKILL.md)
- [成果 README 模板](skills/math-repository-standard/assets/README.template.md)
- [先例与优先权模板](skills/math-repository-standard/assets/PRIORITY.template.md)
- [独立核验文档模板](skills/math-repository-standard/assets/VERIFICATION.template.md)

## 案例仓库

[平方数二进制零位猜想](https://github.com/OurGoldbachProofs/oeis-a214560)展示独立成果的简介和论文入口。[孙智伟猜想合集](https://github.com/OurGoldbachProofs/zhi-wei-sun-conjectures)展示如何在同一题号下分别收录不同命题的证明和反例。

**`Goldbach-Proofs/binary-goldbach-chowla`** 展示了如何发布一项 Lean 形式化成果。首页说明二元 Corrádi–Kátai 猜想的原陈述、全整数结论和偶数目标上的定量改进，并列明随附的 Dirichlet GRH 依赖。贡献记录把提交者、时间和 CI 链接对应到具体定理。[案例仓库及 README](https://github.com/Goldbach-Proofs/binary-goldbach-chowla)

复现时可从 `Results.lean` 找到顶层定理，从 `Audit.lean` 查看命题与公理审计，再通过版本 DOI 定位已公开的源码包。[定理入口](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Results.lean) · [审计入口](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Audit.lean) · [Zenodo 软件归档](https://doi.org/10.5281/zenodo.24971842)
