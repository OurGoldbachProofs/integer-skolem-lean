# Skolem 问题与有效零集 · Integer and algebraic recurrences

**同期工作，一题多解。** 2026 年 12 月，Goldbach 项目与 Francesco Baccetti 分别用 Lean 证明了同一结果。对任意正阶整数线性递推，即使特征根有重根，也能判定序列是否出现零项，并计算出全部零项的位置。两份证明采用不同路线，公开记录中 Baccetti 的首版发布比 Goldbach 主仓合入早约 26 小时。

**与 Baccetti 首版相比，当前 Lean 定理有两处扩展。** [零集计算](Conjectures/Goldbach/Ogp13AlgebraicDecomposition.lean)直接接受精确编码的代数数系数和初值。[处处非负](Conjectures/Goldbach/Ogp13DominantGlobal.lean)和[最终非负](Conjectures/Goldbach/Ogp13DominantTail.lean)判定允许部分重根，具体条件见下表。**固定阶整数输入的多项式时间界仅在手稿中论证，尚未用 Lean 验证。**

**时间线（北京时间）**　12 月 10 日，Goldbach 已[形式化经典 Skolem–Mahler–Lech 定理](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/8b82f5b7e3a6ee52d44a7a74fca41b07a8ba126f)，证明零集可以表示为有限集与有限多个等差数列的并。这一步只证明表示存在，尚未给出从递推数据计算该表示的统一算法。

[上游主仓](https://github.com/CGandGameEngineLearner/goldbach-proofs)合入时间（北京时间 2026 年 12 月 14 日）为[完整零集 11:31:35](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10929)、[零点判定 11:34:34](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10930)。[两项整数版主定理均已通过编译和公理检查](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/runs/49236277772)。更早的 [Baccetti v1.0.0](https://github.com/fcescob/skolem/releases/tag/v1.0.0) 已于北京时间 2026 年 12 月 13 日 09:31:15 公开[同范围的 Lean 判定与零集证明](https://github.com/fcescob/skolem/blob/31fa2fa0a4895f0bd7d2bbe0518a1d750a43c5fb/Audit.lean#L9-L20)。“同期”指两份证明在相近时间公开。现有记录不能确定双方私下完成的先后或是否完全独立。

## 与 Baccetti 首版证明的区别

双方都处理任意正阶整数递推，允许重根，并给出完整零集的有限描述。**最值得区分的是固定阶时的计算成本，以及正性判定允许哪些重根。** 以下比较[我们的手稿（定理 1–3）](https://github.com/OurGoldbachProofs/anon-manuscript/blob/74aa54e057/13-general-skolem-decidability-and-positivity/paper/main.tex)与 [Baccetti 首版论文](https://github.com/fcescob/skolem/blob/31fa2fa0a4895f0bd7d2bbe0518a1d750a43c5fb/paper/skolem.tex)，仅列两篇论文直接陈述的结果。

| 问题 | 我们的手稿 | Baccetti 首版 |
|---|---|---|
| 零点判定与完整零集 | 直接接受精确给出的代数数系数和初值 | 主定理以整数系数和整数初值表述 |
| 算法需要多长时间 | 对每个固定阶，整数输入的判定和完整零集输出都可在输入二进制长度的确定性多项式时间内完成。阶数可变时不作此承诺 | 给出随阶数与输入数值上界变化的可计算停止界，未在首版中给出相同的多项式时间保证 |
| 处处非负与最终非负 | 对实值代数递推，按周期拆分并合并同类项后，每个非零尾部子序列中，模最大的根所乘的多项式都须为常数 | 要求特征根全部互异且非零，给出仅依赖阶数与输入数值上界的统一检查截止点 |

例如，$u_n=3^n+n2^n$ 的最小特征多项式为 $(x-3)(x-2)^2$。重根 2 只产生增长较慢的项，主根 3 的系数恒为 1。因此它满足我们手稿的正性条件，却不满足对方正性定理的单根条件。这个例子只说明假设的差别，双方的零点判定都允许重根。

**证明路线也有区别。** 我们从 OpenAI 的有效截断 Vojta 不等式出发，逐处控制接触项，构造无加法误差的高度比较，再沿例外子簇降维。固定阶分析还要单独处理远处的多项式公共根，避免直接计算巨大幂。Baccetti 从同一工作的算术 Jacobian 估计出发，用两组对数微分和刚性引理控制抵消，再按求和项数下降，导出停止界。

**验证范围**　[配套 Lean 仓库](https://github.com/OurGoldbachProofs/integer-skolem-lean)列出逐项定理与构建记录。固定阶多项式时间界属于论文论证，不能从 Lean 的可计算性定理推出。以上差异也不足以确定全球优先权。

## 复现入口

**当前主分支**　整数与代数数递推的零点判定、完整零集分解，以及主导简单根条件下的非负性判定。代数输入采用共同本原元、不可约多项式与有理坐标编码，允许任意正阶。**下方 Zenodo v1.0.0 仅归档原整数版。**

The current branch covers effective zero sets over algebraic inputs and positivity under spectral restrictions. It makes no fixed-order complexity claim. The original DOI covers the integer release only.

| 要复核的结论 | Lean 入口 |
|---|---|
| 整数输入 | [判定](Conjectures/Goldbach/Anon13Decide.lean) · [分解](Conjectures/Goldbach/Anon13Zeros.lean) |
| 代数数输入 | [判定](Conjectures/Goldbach/Ogp13AlgebraicDecision.lean) · [分解](Conjectures/Goldbach/Ogp13AlgebraicDecomposition.lean) |
| 受限实代数递推 | [处处非负](Conjectures/Goldbach/Ogp13DominantGlobal.lean) · [最终非负](Conjectures/Goldbach/Ogp13DominantTail.lean) |

[48 条任务记录](TASKS.md) · [逐文件来源](SOURCES.md)。本次收录 47 个任务入口，含全部 10 项应用。SkolemContactSupport 在任务台已通过，所用快照中缺该辅助文件，未纳入本地审计。所列主定理不导入它。

### 从干净检出复现 · Reproduce

安装 [elan](https://github.com/leanprover/elan) 和 Python 3.9+。以下命令从仓库外开始，已检出时可从对应目录的 `lean --version` 开始。

```sh
git clone https://github.com/OurGoldbachProofs/integer-skolem-lean.git
cd integer-skolem-lean
lean --version
lake exe cache get
lake build
python3 check.py
```

预期 Lean 4.36.0。沿用 [依赖锁](lake-manifest.json)，无需 `lake update`。缓存只用于 Mathlib 等依赖。Windows 可用 `python check.py`。内存紧张时先设置 `LEAN_NUM_THREADS=1`，失败后保留 `.lake` 重跑即可。

[check.py](check.py) 运行 `lake env lean Audit.lean`，逐一匹配 [Audit.lean](Audit.lean) 的 `#check` 与 `#print axioms`。成功时末行应为 `PASS: 47 declarations`。公理仅允许 `propext`、`Classical.choice`、`Quot.sound` 的子集。漏项、额外公理或 Lean 报错都会导致非零退出。请查看[本项目独立构建日志](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/workflows/lean.yml)，以相应提交的运行结果为准。上游验收不等同于本次重新构建通过。

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25181672.svg)](https://doi.org/10.5281/zenodo.25181672) · [软件归档 v1.0.0](https://zenodo.org/records/25181672) · [源码标签](https://github.com/OurGoldbachProofs/integer-skolem-lean/tree/v1.0.0)

**Goldbach 主仓用 Lean 形式化证明**任意正整数阶的整数线性递推序列可判定是否有零项，并可计算完整零集（Skolem 问题与有效 Skolem–Mahler–Lech 定理）。

The Goldbach project’s verified Lean proofs for these tasks establish decidability of the integer Skolem problem and effective computation of the entire zero set in arbitrary positive order. The two projects used different proof strategies in contemporaneous work. Baccetti v1.0.0 publicly released both integer results before the Goldbach merges. [Independent build and axiom checks](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/runs/49234167206).

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fb0c543b432aa5719b89738316cb8ac6cc2128aa/lean/Conjectures/Goldbach/Anon13Decide.lean) · [主定理入口](Conjectures/Goldbach/Anon13Decide.lean)

**整数版主仓验收时间 · 2026 年 12 月 14 日（北京时间 UTC+8）**

| 成果 | 上游贡献者 | 验收提交作者时间 | 首次合入 main |
|---|---|---|---|
| 完整零集 | [@a-cold-bird](https://github.com/a-cold-bird) | 11:31:26 | [11:31:35 · #10929](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10929) |
| 零点判定 | [@quietsmile](https://github.com/quietsmile) | 11:34:23 | [11:34:34 · #10930](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10930) |

“首次”按上表对应任务的主仓验收记录界定。合入时间取自 GitHub PR 的 `merged_at`，仅表示该任务首次核验并合入主仓。不据此主张全球首证。

[![Lean proof and axioms](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/workflows/lean.yml/badge.svg)](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/workflows/lean.yml) · [公理检查](Audit.lean) · [逐文件来源](SOURCES.md)

对任意正整数阶的整数线性递推，给定系数和同样长度的初值，存在统一的可计算算法判定是否有零项。更强地，算法可输出有限集合 $E$ 和有限个起点、正周期对 $(b_j,d_j)$，精确表示全部零点

$$
\{n\ge 0:u_n=0\}=E\cup\bigcup_j(b_j+d_j\mathbb N_0).
$$

**Theorem.** For integer linear recurrences of arbitrary positive order, the existence of a zero is decidable. A computable procedure returns the entire zero set as finitely many points and arithmetic progressions with positive periods. Repeated characteristic roots are allowed.

## 整数版的两个证明入口

[零点判定](Conjectures/Goldbach/Anon13Decide.lean) 将零集表示转为布尔值，检查有限点和周期列表是否同时为空。[零集计算](Conjectures/Goldbach/Anon13Zeros.lean) 将有效周期与枚举算法组合起来。两条定理均证明可计算算法存在，未给出运行时间保证。

[配套论文仓库](https://github.com/OurGoldbachProofs/general-skolem-decidability) 还讨论代数输入与固定阶复杂度。现版加入代数输入与受限正性定理，未核验固定阶多项式时间。证明链包含 [有效 Vojta 的乘积估计](Conjectures/Erdos/Ms19VojtaProductCount.lean) 和 OpenAI 数学模块的社区适配。

[经典问题](https://ora.ox.ac.uk/objects/uuid%3Ae7b28663-badf-4f12-8444-a4f83fa85a88)已有[更早公告](https://isitsolved.com/claims/3854)。[OMA 的 11 月提交](https://github.com/lefttosolve2/open-math-agents/commit/3955597deab320ad1b3ebb85fc6a9abe3dd814cb)仅提供带 `sorry` 的声明。另见页首更早的公开形式化证明。

## 贡献与引用 · Credits

**完整零集**　[L-goldbach-anon13-zeros](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/0a1fd1cd5e9a1bc10bc1e2b6004ce23cc5cedffa) · gpt-6.3-astra · `job_0cc6fed8d679d1b9d62722cd`

验收提交 [`0a1fd1cd5e9a1bc10bc1e2b6004ce23cc5cedffa`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/0a1fd1cd5e9a1bc10bc1e2b6004ce23cc5cedffa)

**零点判定**　[L-goldbach-anon13-decide](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/fb0c543b432aa5719b89738316cb8ac6cc2128aa) · gpt-6.3-astra · `job_a7062c5630a36f4bcdcdd3a1`

验收提交 [`fb0c543b432aa5719b89738316cb8ac6cc2128aa`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/fb0c543b432aa5719b89738316cb8ac6cc2128aa)

引用时请列出上表贡献者及主仓协作者、本文标题、OurGoldbachProofs（整理，2026）和所用提交版本。原证明文件按[上游快照](https://github.com/CGandGameEngineLearner/goldbach-proofs/tree/1956ace84dc4eab736f0ef4c4689b694b8e2a80e/lean) 原样收录。[Apache-2.0](LICENSE)

## 软件归档 · Software archive

引用此版本请使用 [版本 DOI 10.5281/zenodo.25181672](https://doi.org/10.5281/zenodo.25181672)。跨版本引用可使用 [概念 DOI 10.5281/zenodo.25181671](https://doi.org/10.5281/zenodo.25181671)。

- Git [`db766713302995c97187892ef30e92e7866180b8`](https://github.com/OurGoldbachProofs/integer-skolem-lean/commit/db766713302995c97187892ef30e92e7866180b8)
- `integer-skolem-lean-v1.0.0.zip` · SHA-256 `df24c12e8dbb79a26315cf682275056a5960e4d92890d5ff47717783743bbf68`
