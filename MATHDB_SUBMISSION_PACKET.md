# MathDB Submission Packet — JSP-000010 (`abc` Conjecture, MathDB #316096)

> **Status:** Public release [`v1.0.0`](https://github.com/haoruilee/jsp-000010-exposition/releases/tag/v1.0.0) (`immutable: true`) is published; **no MathDB upload, receipt, PR, or issue has been submitted yet.** Complete `@haoruilee` editorial sign-off and confirm pilot activation before submitting manually in a browser.  
> **Pilot Rollout Note:** Per `TheJustinSunPrize/awards` [`problems/mathdb-pilot.json`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/mathdb-pilot.json), `rules_version: "mathdb"` currently records `rollout.status: "prepared"` (`effective_at: null`, `activation_evidence: null`). Formal automatic claims begin after activation is announced and the official MathDB account is configured. Check live status on MathDB before submitting.  
> **Official Prize Team Contact:** **`thejustinsunprize@hejustinsun.com`** (official prize-team mail comes from **`@hejustinsun.com`**). Never post private identity evidence, email addresses, payment details, or seed phrases in public GitHub issues or MathDB pages.  
> **Manual Gate:** `https://mathdb.com/p/316096/abc-conjecture` returned HTTP `403` (anti-bot gate) to automated fetches; `@haoruilee` must open and submit manually in a browser.

---

## Release Placeholders (Complete Before Submitting)

| Field | Value |
| --- | --- |
| Public repository URL | `https://github.com/haoruilee/jsp-000010-exposition` |
| Immutable release tag | `v1.0.0` (`immutable: true`) |
| Full 40-char commit SHA | `286c0e944ab591742985bd4863d8233a06c06ba5` |
| Direct URL to `EXPOSITION.md` at tag | `https://github.com/haoruilee/jsp-000010-exposition/blob/286c0e944ab591742985bd4863d8233a06c06ba5/EXPOSITION.md` |
| Direct URL to `SOURCES.md` at tag | `https://github.com/haoruilee/jsp-000010-exposition/blob/286c0e944ab591742985bd4863d8233a06c06ba5/SOURCES.md` |
| SHA-256 of `EXPOSITION.md` | `c547ecd95f970500d9d2fe9ccd62d4d66e3ff0d312c96c4d17a4e766afbd4f2a` |
| Publication timestamp (UTC) | `2026-12-25T01:34:00Z` |

---

## English Submission Copy

- **Problem:** `JSP-000010 · abc conjecture` ([MathDB #316096](https://mathdb.com/p/316096/abc-conjecture))
- **Category:** **Exposition (20% MathDB pilot track)** — *not* a Solution (50%) or Lean (30%) priority claim
- **Contributor:** `@haoruilee`
- **Rules version:** `mathdb`
- **Fixed material link:** `https://github.com/haoruilee/jsp-000010-exposition/blob/286c0e944ab591742985bd4863d8233a06c06ba5/EXPOSITION.md` (Release [`v1.0.0`](https://github.com/haoruilee/jsp-000010-exposition/releases/tag/v1.0.0), `immutable: true`, commit `286c0e944ab591742985bd4863d8233a06c06ba5`, published `2026-12-25T01:34:00Z`)
- **Title:** *The abc Conjecture (JSP-000010 / MathDB #316096): A Lean-Aligned Exposition*

### Summary for MathDB Reviewers

This committee-grade exposition explains the classical Masser–Oesterlé *abc* conjecture (1985/1988) and maps OpenAI's family-383 Lean 4 formalization (`openai/math`, commits `0a7d702ba75db81ba09de7600adeefcd637588c1` and `d8a83e95f2784780115951f4e26343f0de305676`) directly to its accompanying 82-page manuscript and to `FormalConjectures/Wikipedia/ABC.lean` (`dafc97c4`).

Key contents:
1. Classical Masser–Oesterlé statement, radical and quality definitions, and verified infinite families showing why exponent $1 + \varepsilon$ is sharp.
2. Exact diff confirming that `OAI.NumberTheory.ABC.{abc, abc.variants.lt_constant_mul, abc.variants.quality}` match `FormalConjectures/Wikipedia/ABC.lean` and `JSP-000010` verbatim (including the `a = b` `Pairwise Nat.Coprime` nuance handled in `Main.lean`), plus a side-by-side comparison of manuscript Theorem A (`tow_6`) against Lean's proved 4-tower `EffectiveABC.cutoff δ`.
3. Dual-route proof architecture (with Mermaid diagram) covering both the direct non-effective proof (`ClassicalABC`, 507 modules / 104,499 lines) and the effective three-marked-line proof (`EffectiveABC`, 569 modules / 117,320 lines), mapped module-by-module to `OAI/NumberTheory/ABC/*` and concrete constants in `Scale.lean`.
4. Eight worked Diophantine consequences bridged in Lean via Andrew Sutherland's `ClassicalABCBridge.lean` (`Fermat–Catalan`, `Pillai`, `weak Hall`, four `Erdős #936` variants, and `Erdős #977` factorial variant), with explicit scope limits.
5. Full summary of Sutherland's independent verification (2026-12-15, 1,189 modules / 248,201 lines, Lean `v4.34.1`, Mathlib `d13f23b7`, all 11 theorems depending solely on `[propext, Classical.choice, Quot.sound]`, passing `leanchecker`, `lean4lean`, `con-leche`, `con-ron`, `nanoda`, `lake comparator`, and standalone Comparator `v4.34.0`), honest caveats (7 lexical `admit` hits, `v4.36.0` `lean4lean` export incompatibility, Mathlib pinning gap in `CrossCheck.lean`, lack of line-by-line human audit), and historical context covering the earlier 2026-12-07 Alpöge–Anonymous–Claude announcement, `lsernau/abc-lean` (2026-12-18 / verified 2026-12-20), and prior closed `TheJustinSunPrize/awards` issues (`#2`, `#2058`, `#3025`, `#5026`, `#5145`, `#5511`).
6. Transparent AI-authorship and AI-drafting disclosures, plus verified bibliography and `SOURCES.md` provenance log.

### Disclosures
- This submission claims **Exposition (20%)** only. It makes no priority claim over the mathematical proofs or Lean formalizations.
- Underlying OpenAI proofs/manuscripts were produced by an unnamed internal OpenAI model (Apache-2.0); parallel AAC/`lsernau/abc-lean` proofs used Claude (Anthropic); Sutherland's verification pages were written/run with Claude Code; this exposition was drafted with AI assistance from primary public sources and reviewed by `@haoruilee`.
- Prose license: **CC BY 4.0**. Quoted Lean excerpts from Apache-2.0 repositories remain under **Apache-2.0**.

---

## 中文提交文案（Chinese Submission Copy）

- **题目：** `JSP-000010 · abc 猜想`（[MathDB #316096](https://mathdb.com/p/316096/abc-conjecture)）
- **申报类别：** **科普与阐释 / Exposition（MathDB 试点 20% 份额）**——不涉及 Solution（50%）或 Lean（30%）优先权主张
- **贡献者：** `@haoruilee`
- **规则版本：** `mathdb`
- **固定版本材料链接：** `https://github.com/haoruilee/jsp-000010-exposition/blob/286c0e944ab591742985bd4863d8233a06c06ba5/EXPOSITION.md`（不可变 GitHub Release 标签 [`v1.0.0`](https://github.com/haoruilee/jsp-000010-exposition/releases/tag/v1.0.0)，`immutable: true`，提交哈希 `286c0e944ab591742985bd4863d8233a06c06ba5`，发布时间 `2026-12-25T01:34:00Z` UTC，SHA-256：`c547ecd95f970500d9d2fe9ccd62d4d66e3ff0d312c96c4d17a4e766afbd4f2a`）
- **标题：** *abc 猜想（JSP-000010 / MathDB #316096）：与 Lean 形式化对齐的评委会级阐释*

### 供 MathDB 审稿人参考的内容摘要

本文对经典的 Masser–Oesterlé *abc* 猜想（1985/1988）进行了系统阐述，并将 OpenAI `family 383` 的 Lean 4 形式化（`openai/math`，提交 `0a7d702ba75db81ba09de7600adeefcd637588c1` 与 `d8a83e95f2784780115951f4e26343f0de305676`）与其 82 页手稿及 `FormalConjectures/Wikipedia/ABC.lean`（`dafc97c4`）逐条对齐。

主要内容包括：
1. 经典 Masser–Oesterlé 陈述、根基 $\operatorname{rad}(abc)$ 与质量 $q(a,b,c)$ 定义，以及经算术验证的无穷反例族，说明指数 $1 + \varepsilon$ 的紧致性。
2. 逐行比对确认 `OAI.NumberTheory.ABC.{abc, abc.variants.lt_constant_mul, abc.variants.quality}` 与 `FormalConjectures/Wikipedia/ABC.lean` 及 `JSP-000010` 完全一致（含 `Main.lean` 对 $a = b$ 时 `Pairwise Nat.Coprime` 的处理），并明确区分手稿 Theorem A（六层幂塔 `tow_6`）与 Lean `EffectiveABC.lean` 实际证出的四层幂塔 `cutoff δ`。
3. 双路线证明架构与 Mermaid 流程图：同时覆盖直接非有效证明（`ClassicalABC`，507 个模块 / 104,499 行 Lean）与三标点射影直线有效证明（`EffectiveABC`，569 个模块 / 117,320 行 Lean），精确映射至 `OAI/NumberTheory/ABC/*` 模块及 `Scale.lean` 常数。
4. 基于 Andrew Sutherland `ClassicalABCBridge.lean` 的 8 个丢番图推论（Fermat–Catalan、Pillai、弱 Hall 猜想、Erdős #936 四个变体及 Erdős #977 阶乘变体），并说明边界条件（例如弱 Hall 的 $1/2 - \varepsilon$ 不蕴含原版 $1/2$）。
5. 汇总 Sutherland（2026-12-15）的独立机器验证结果（1,189 个模块 / 248,201 行 Lean，Lean `v4.34.1`，Mathlib `d13f23b7`，全部 11 条定理仅依赖 `[propext, Classical.choice, Quot.sound]`，通过 `leanchecker`、`lean4lean`、`con-leche`、`con-ron`、`nanoda`、`lake comparator` 与独立 Comparator `v4.34.0`），如实披露验证局限（源码扫描 7 处词法 `admit`、`v4.36.0` `lean4lean` 导出格式不兼容、`CrossCheck.lean` 使用证明方 Mathlib、尚未经人工逐行通读），并客观交代 2026-12-07 Alpöge–Anonymous–Claude 公告、`lsernau/abc-lean`（2026-12-18 / 2026-12-20 验证）以及 `TheJustinSunPrize/awards` 历史上已关闭的相关 PR/Issue（`#2`、`#2058`、`#3025`、`#5026`、`#5145`、`#5511`）。
6. 透明的 AI 创作与起草披露、核验书目及 `SOURCES.md` 溯源记录。

### 披露声明
- 本次提交仅申报 **Exposition（20%）** 类别，不对数学证明或 Lean 形式化的首发优先权作任何主张。
- `openai/math` 的证明与手稿由未具名的 OpenAI 内部模型生成（Apache-2.0）；文中所涉并行工作 `alpoge-anon-claude` / `lsernau/abc-lean` 由 Claude（Anthropic）协助完成；Sutherland 验证页面标注使用 Claude Code 运行与撰写；本阐释草稿在公开一手来源基础上由 AI 辅助起草，需由 `@haoruilee` 审阅后发布并手工提交。
- 文本许可：**CC BY 4.0**；所引 Apache-2.0 仓库 Lean 代码片段保留 **Apache-2.0** 许可。

---

## Pre-Submission Checklist for `@haoruilee`

- [ ] Review `EXPOSITION.md`, `SOURCES.md`, and `LICENSE` thoroughly for accuracy and voice.
- [ ] Confirm whether `TheJustinSunPrize/awards` MathDB pilot rollout status has moved beyond `prepared` to active.
- [x] Create a public GitHub repository, push the reviewed files, tag an immutable release (`v1.0.0`, `immutable: true`), and compute `sha256sum EXPOSITION.md`.
- [x] Fill all release metadata fields above with the exact URLs, tag, full 40-char commit SHA, UTC timestamp, and SHA-256 digest.
- [ ] Open `https://mathdb.com/p/316096/abc-conjecture` in a browser, confirm the live statement matches `JSP-000010`, and submit under the **Exposition** track.
- [ ] Keep any private identity verification correspondence exclusively via **`thejustinsunprize@hejustinsun.com`** (official prize-team domain **`@hejustinsun.com`**); never post private details publicly.
