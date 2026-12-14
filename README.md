# 整数线性递推的 Skolem 问题 · The integer Skolem problem

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25181672.svg)](https://doi.org/10.5281/zenodo.25181672) · [软件归档 v1.0.0](https://zenodo.org/records/25181672) · [源码标签](https://github.com/OurGoldbachProofs/integer-skolem-lean/tree/v1.0.0)

**Goldbach 主仓首次用 Lean 形式化证明**任意正整数阶的整数线性递推序列可判定是否有零项，并可计算完整零集（Skolem 问题与有效 Skolem–Mahler–Lech 定理）。

The Goldbach project’s first verified Lean proofs for these tasks establish decidability of the integer Skolem problem and effective computation of the entire zero set in arbitrary positive order. Priority is scoped to the upstream tasks. [Independent build and axiom checks](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/runs/49234167206).

**上游仓库**　[CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs) · [原始证明](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/fb0c543b432aa5719b89738316cb8ac6cc2128aa/lean/Conjectures/Goldbach/Anon13Decide.lean) · [主定理入口](Conjectures/Goldbach/Anon13Decide.lean)

**主仓首杀时间 · 2026 年 12 月 14 日（北京时间 UTC+8）**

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

## 两个证明入口

[零点判定](Conjectures/Goldbach/Anon13Decide.lean) 将零集表示转为布尔值，检查有限点和周期列表是否同时为空。[零集计算](Conjectures/Goldbach/Anon13Zeros.lean) 将有效周期与枚举算法组合起来。两条定理均证明可计算算法存在，未给出运行时间保证。

[配套论文仓库](https://github.com/OurGoldbachProofs/general-skolem-decidability) 还讨论代数输入与固定阶复杂度。这里仅核验整数版上述两条结论。证明链包含 [有效 Vojta 的乘积估计](Conjectures/Erdos/Ms19VojtaProductCount.lean) 和 OpenAI 数学模块的社区适配。

[经典问题](https://ora.ox.ac.uk/objects/uuid%3Ae7b28663-badf-4f12-8444-a4f83fa85a88)已有[更早公告](https://isitsolved.com/claims/3854)。[OMA 的 11 月提交](https://github.com/lefttosolve2/open-math-agents/commit/3955597deab320ad1b3ebb85fc6a9abe3dd814cb)仅提供带 `sorry` 的声明。完整证明的全球优先权待核实。

## 复现 · Reproduction

[首次独立构建日志](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/runs/49234167206) · [最新工作流记录](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/workflows/lean.yml)

```sh
git clone https://github.com/OurGoldbachProofs/integer-skolem-lean.git
cd integer-skolem-lean
lean --version
lake exe cache get
lake build
lake env lean Audit.lean
```

Lean 4.36.0 · [依赖锁定](lake-manifest.json)。[独立 CI](https://github.com/OurGoldbachProofs/integer-skolem-lean/actions/workflows/lean.yml) 复用 Mathlib 缓存，从源码构建项目，对主定理和关键输入运行 `#check` 与 `#print axioms`。请以对应提交的日志为准，只有构建成功且各项公理恰为 `propext`、`Classical.choice` 和 `Quot.sound` 才通过。上游验收与独立复核分开记录。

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
