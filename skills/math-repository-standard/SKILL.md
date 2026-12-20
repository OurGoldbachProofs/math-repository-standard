---
name: math-repository-standard
description: 整理 OurGoldbachProofs 数学成果。用于原创筛选、GitHub 与预印本查重、孙智伟猜想合集、独立建仓、论文编写、README 与 About、Lean 证明归档和发布验收。
---

# OurGoldbachProofs 数学成果仓库规范

适用于 OurGoldbachProofs 的每个数学成果仓库，包括纸面证明、已完成形式化、部分形式化、社区拆题框架和数值实验。发布前完成下列适用项，维护现有仓库时同步修正与当前证据不一致的说法。新建或规范化成果仓库时，在根目录 `AGENTS.md` 保留已有指引并链接[组织规范](https://github.com/OurGoldbachProofs/math-repository-standard)，以便后续维护沿用同一标准。按用户要求的范围修改指定仓库，保留已有证明、署名和许可证。

## 原创成果的筛选与归档

1. 先读原题、冻结声明和最终定理。写出对象、量词、边界、假设、结论及实际用到的外部结果。辨别反驳、条件证明、有限验证、已有证明移植和新的数学推导。按数学结论去重，分别统计任务、定理和论文。
2. 归档原创成果前，查 GitHub 公开仓库、提交和 PR，以及 arXiv、Zenodo 等预印本平台。用题号、公式变体、中英文题面、作者和更一般的定理交叉搜索。按题材补查 OEIS 历史、OpenAlex、MathOverflow、Left to Solve 等。打开原文比对，记录最早覆盖该结论的版本和公开时间。检查已有结果组合后能否推出新命题。
3. **按项目收录标准，检索后未发现早于我方的同范围完整解答，即可按原创成果收录。** 公开写明“截至某日，在所查公开来源中未发现更早的同范围完整解答”。注明检索局限。查询失败、缺少原文或日期冲突时写明待核实，不能把访问失败算作查无先例。按[先例模板](assets/PRIORITY.template.md)记录证据。
4. 如有更早完整解答，不将该结论作为新发现收录。新方法、首次形式化或推广须单独比较。若已有条件证明、部分情形或更弱界，点明本次补齐的缺口与复用来源。核查 GRH 等输入的依赖和公开时点，分别陈述数学首证与完整 Lean 证明的检索结论。
5. 查组织已有仓库、目录、论文和提交。孙智伟提出的猜想放入[专门合集](https://github.com/OurGoldbachProofs/zhi-wei-sun-conjectures)。按提问者和命题分支核对，保留同编号其他论文及反例。同步目录、任务记录、依赖、摘要和论文索引。其他成果优先归入匹配的已有专题，没有合适合集再独立建仓。仅维护文档时按用户指定范围操作。

## 仓库标题与 GitHub 元数据

- 新仓库用简短的英文小写连字符名称，取自定理、猜想或专题。README H1 用读者熟悉的数学名称，并在需要时标明 Lean 形式化、证明框架、结果范围或猜想年份。已有仓库的 slug 涉及链接和引用稳定性，重命名前核对迁移范围。
- GitHub About 要让读者在仓库列表中就能看懂**解决了什么猜想、得到了什么结论**。先写中文，空间允许时补同义英文。保留关键条件、反例或适用范围。用纯文本，避免只列题号、工具和文件。合集写清专题和代表性结论。Homepage 指向官方项目页、公开任务页或版本 DOI。
- 示例「证明了 OEIS A214560 猜想，随着 n 趋于无穷，n² 的二进制表示中 0 的个数也趋于无穷。Lean 4 proof that the number of zeros in the binary expansion of n² tends to infinity with n.」
- 实际设置 GitHub Topics。包含数学领域、具体主题和适用的工具或产物，例如 `number-theory`、`dirichlet-characters`、`lean4`、`mathlib`、`formalization-scaffold`。完整形式化可用 `formal-verification`。使用小写字母、数字和连字符，每项至多 50 字符，总数至多 20。编辑后从 GitHub 读回 About、Homepage 与 Topics。

## README 首页与数学内容

- 首页首屏交代研究问题、主要结果及证据状态。按结果写明量词、适用对象、假设和结论，链接对应定理或手稿节次。若为猜想，给出原始表述及文献。仅在起点及完成事件有出处时写悬置年数，并标明该事件的实际状态。
- 说明改进来自扩大适用范围、提高速率、减弱假设或推广对象中的哪一项。引用同一数学范围内的基线或文献。有实质方法差异时，点名双方关键引理和推导步骤，并交代共享工具。对历史优先权限定结论、版本与检索范围，区分预印本及其公开可查的形式化状态。
- 首页突出数学问题、价值、证明思路、论文、证明入口、贡献者及引用。中文与英文摘要应陈述同样的假设和结果。使用 [README 模板](assets/README.template.md)，删去不适用的提示。
- **README 不写编译报告。** 构建命令、环境版本、缓存、哈希、CI 日志、测试统计、待编译事项和公理检查输出统一放入根目录 `VERIFICATION.md`，首页只留一个复现链接。数学前提、证明缺口和结论范围仍须在首页写清。

## 证明、提交时间与归档

按[核验模板](assets/VERIFICATION.template.md)独立记录技术细节。下列检查按成果类型执行。

- 从原仓抽取成果时保留证明的传递依赖、入口、工具链与依赖锁定、许可证和上游来源。将必要模块纳入默认构建。在独立检出中运行声明的入口，记录提交、环境、命令、退出状态及源码重编和缓存复用的范围，公开可查的 CI 日志放在相应声明旁。
- 对 Lean 的顶层定理和关键依赖运行 `#check` 和 `#print axioms`，同时核对形式化命题与纸面陈述。记录 `sorryAx`、额外公理、显式假设及外部证明来源。分别呈现可构建项目、经核验的证明、接口假设、部分形式化、纸面论证和有限数值检查。如果未能运行验证，写明已运行的步骤和具体状态。通过零点结果等外部形式化取得的输入应链接到对应定理和版本。
- 对已核验的关键提交记录作者账号、任务链接、提交 SHA、证明内容、合入 PR 及 CI 证据。有可靠记录时，公开推送、合入和完成 CI 分别标注精确时间，至少到分钟，并写明时区。Git 作者时间与服务器公开事件各自注明来源。优先权比较采用可核验的公开记录。
- **新生成的成果论文作者栏统一写 `OurGoldbachProofs`。** LaTeX 使用 `\author{OurGoldbachProofs}`。论文元数据、推荐引用及论文归档记录使用相同作者署名。可公开的个人贡献在论文致谢、README 或贡献者表中按任务和提交列明。尊重已有论文的署名和第三方材料的权利。
- 已公开的论文、代码分别链接到实际版本和 DOI。区分软件版本 DOI、论文 DOI、概念 DOI 与尚未发布的预留 DOI。核对归档对应的 tag、提交、文件与许可证。提交前检查 README 的命令、证据链接和论文元数据。

## 论文和发布验收

- 整理原创成果时配套英文数学论文。相关定理可合写，已有论文先核对再增补。写清原题、定理、已知结果、关键引理和推导、证书检查方法、依赖、文献及致谢。若正文依赖 Lean 中未展开的步骤，标出具体声明与范围。保留 AI 参与情况和原始贡献。
- 提供 PDF、LaTeX 源文件和可单独排版的 arXiv 源码包。核对 PDF 作者、公式、引文、内部链接和源码包内容。打包完成不代表已向 arXiv 投稿。按实际状态说明预印本、同行评议及 DOI。
- 发布前复查差异、许可、链接、论文包及仓库核验脚本。按授权发布后，从 GitHub 读回默认分支提交、About、Homepage、Topics 和论文文件，对照本地版本。汇报仓库、提交、论文链接、查重结论及未完成的核验。

## 案例仓库

参考 [A214560 独立成果](https://github.com/OurGoldbachProofs/oeis-a214560) 的 About 和论文入口，以及[孙智伟合集的先例对照](https://github.com/OurGoldbachProofs/zhi-wei-sun-conjectures/blob/main/PRIORITY.md)与[多稿目录](https://github.com/OurGoldbachProofs/zhi-wei-sun-conjectures/tree/main/papers)。

整理 Lean 成果时，可参考 `Goldbach-Proofs/binary-goldbach-chowla` 的双语首页、数学结果对照、提交者与时间表、顶层定理入口、公理审计和软件归档。[案例仓库](https://github.com/Goldbach-Proofs/binary-goldbach-chowla) · [定理入口](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Results.lean) · [公理审计](https://github.com/Goldbach-Proofs/binary-goldbach-chowla/blob/main/Audit.lean)
