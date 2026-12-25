# The *abc* Conjecture (JSP-000010 / MathDB #316096): A Lean-Aligned Exposition

> **Track:** The Justin Sun Prize — MathDB Pilot, **Exposition (20%)**  
> **Problem:** `JSP-000010 · abc conjecture` · [MathDB #316096](https://mathdb.com/p/316096/abc-conjecture)  
> **Primary Formalization Analyzed:** `openai/math` pinned at [`0a7d702ba75db81ba09de7600adeefcd637588c1`](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1) (2026-12-12) and its verification revision [`d8a83e95f2784780115951f4e26343f0de305676`](https://github.com/openai/math/tree/d8a83e95f2784780115951f4e26343f0de305676) (2026-12-15)  
> **Draft Date:** 2026-12-25 (UTC) · **Contributor Handle:** `@haoruilee`  
> **Disclosure:** The underlying mathematics and Lean proofs in `openai/math` were produced by an unnamed internal OpenAI model (per `openai/math` `README.md`). Parallel proofs cited for context (`alpoge-anon-claude` / `lsernau/abc-lean`) were developed using Claude (Anthropic). Independent verification runs reported by Andrew Sutherland (MIT) were executed with Claude Code. **This exposition draft was prepared with AI assistance from primary public sources, without claiming original mathematical proof, Lean formalization, or priority.** All prose is licensed CC BY 4.0; quoted Lean excerpts retain Apache-2.0 (see [LICENSE](LICENSE)).

---

## 1. Executive Summary

**Yes: `openai/math` contains complete, axiom-clean Lean 4 proofs of the exact classical Masser–Oesterlé *abc* conjecture**, matching `google-deepmind/formal-conjectures`'s `FormalConjectures/Wikipedia/ABC.lean` declarations and satisfying the catalog statement of `JSP-000010`.

Specifically, within `openai/math` family 383 (*Diophantine problems*), two separate Lean entry points establish the classical *abc* conjecture over the positive integers:

1. **Direct (non-effective) classical proof — `ClassicalABC`:** [`OAI.NumberTheory.ABC.Main`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ABC/Main.lean) proves `abc`, `abc.variants.lt_constant_mul`, and `abc.variants.quality` directly from the *finite obstruction* theorem (`OAI.NumberTheory.ABC.finite_obstruction`) via bounded-exponent digit encodings, Witt-vector jets, rational packet transport, and adelic tensor geometry. Together with its repository imports, `ClassicalABC` comprises **507 modules and 104,499 lines of Lean**.
2. **Effective proof via the three-marked line — `EffectiveABC`:** [`OAI.NumberTheory.ABC.Effective.Main`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/ABC/Effective/Main.lean) proves six theorems — including an explicit logarithmic radical bound (`log_radical_bound`), an explicit multiplicative bound (`explicit_abc_bound`), attainment of the least multiplier below an explicit cutoff (`strict_cutoff`, `optimal_multiplier`), and uniform primitive recursive computability of the maximizing triples and optimum (`primrec_maximizers`, `primrec_optimum`). Together with its repository imports, `EffectiveABC` comprises **569 modules and 117,320 lines of Lean**.

Andrew Sutherland (MIT) independently built and checked all four family-383 challenges (`ClassicalABC`, `EffectiveABC`, `SharpHigherABC`, `MinimalFourTermException`; **1,189 modules and 248,201 lines of Lean** in total) at commit `d8a83e95f278` (2026-12-15), noting that the solution exports of all four challenges and the challenge exports of `ClassicalABC`, `EffectiveABC`, and `SharpHigherABC` are **byte-identical** to those of `0a7d702ba75d` (2026-12-12). Every check passed, and all 11 theorems depend solely on Lean's three standard axioms `[propext, Classical.choice, Quot.sound]`.

> **Key Distinctions for Committee Review**
> - **Formalization vs. priority:** This exposition is submitted strictly under the **Exposition (20%)** track. Earlier public claims exist in the ecosystem: Levent Alpöge announced Claude-assisted proofs on **2026-12-07**, Sutherland published verification of the Alpöge–Anonymous–Claude Lean proofs on **2026-12-16**, and Luke Sernau released a shorter rewriting (`lsernau/abc-lean`) on **2026-12-18** (verified **2026-12-20**). OpenAI's release explicitly disclaims priority.
> - **Manuscript vs. Lean constants:** The accompanying manuscript (`paper.pdf`, 2026-12-11 edition) states Theorem A with a height-6 tower threshold $\operatorname{tow}_6(10^{15}(1+\lceil 1/\varepsilon\rceil))$, whereas the Lean formalization `EffectiveABC.lean` proves a tower-of-height-4 explicit cutoff `cutoff δ`. The manuscript's Theorem D (triply exponential bound on exceptional dyadic intervals) and Theorems B–C (moving binary forms and uniform heights on marked curves) are broader than or structured differently from the Lean comparator statements. Details appear in Section 3.3 and Section 6.2.
> - **External verification vs. human reading:** Machine checking guarantees kernel acceptance of the stated Lean types against Mathlib `d13f23b7` with standard axioms; it does **not** certify line-by-line human comprehension of 248,201 lines of AI-authored Lean or textbook fidelity of every auxiliary definition in `SharpHigherABC` and `MinimalFourTermException`.

---

## 2. Classical Statement, Radical, and Sharpness of $1 + \varepsilon$

### 2.1 The Masser–Oesterlé Conjecture (1985 / 1988)

For a positive integer $n$, the **radical** of $n$ is the product of its distinct prime divisors:

$$\operatorname{rad}(n) = \prod_{\substack{p \mid n \\ p \text{ prime}}} p,$$

with the empty product giving $\operatorname{rad}(1) = 1$. Repeated prime exponents are stripped away: for instance, $\operatorname{rad}(12) = 2 \cdot 3 = 6$, $\operatorname{rad}(16) = 2$, and $\operatorname{rad}(17) = 17$.

A triple $(a, b, c) \in \mathbb{N}^3$ is an ***abc* triple** if $a, b, c > 0$, $\gcd(a, b) = 1$ (equivalently $a, b, c$ are pairwise coprime when $a + b = c$), and $a + b = c$. Its **quality** is

$$q(a, b, c) = \frac{\log c}{\log \operatorname{rad}(abc)}.$$

(Since $a, b \ge 1$ implies $c = a + b \ge 2$, we always have $\operatorname{rad}(abc) \ge 2$ and $\log \operatorname{rad}(abc) > 0$.)

The **abc conjecture**, formulated by David Masser (1985) and Joseph Oesterlé (1988) in connection with Szpiro's conjecture on elliptic curves, asserts three equivalent statements:

1. **Finite-exception form (`abc`):** For every real $\varepsilon > 0$, there are only finitely many coprime positive integer triples $(a, b, c)$ with $a + b = c$ such that
   $$c > \operatorname{rad}(abc)^{1+\varepsilon}.$$
2. **Uniform constant form (`abc.variants.lt_constant_mul`):** For every real $\varepsilon > 0$, there exists a constant $K_\varepsilon > 0$ such that for all coprime positive integer triples $(a, b, c)$ with $a + b = c$,
   $$c < K_\varepsilon \operatorname{rad}(abc)^{1+\varepsilon}.$$
3. **Quality form (`abc.variants.quality`):** For every real $\varepsilon > 0$, only finitely many coprime positive integer triples $(a, b, c)$ with $a + b = c$ satisfy $q(a, b, c) > 1 + \varepsilon$.

Equivalence of (1) and (3) follows immediately from taking logarithms, since $\log \operatorname{rad}(abc) > 0$. From (2) at $\varepsilon/2$ one deduces (1) at $\varepsilon$: any exception to $c \le \operatorname{rad}(abc)^{1+\varepsilon}$ satisfies $\operatorname{rad}(abc)^{1+\varepsilon} < c < K_{\varepsilon/2} \operatorname{rad}(abc)^{1+\varepsilon/2}$, bounding $\operatorname{rad}(abc) < K_{\varepsilon/2}^{2/\varepsilon}$ and hence bounding $c$ (this is literally the proof of `OAI.NumberTheory.ABC.abc` in `Main.lean`, lines 63–87). Conversely, from (1) one takes $K_\varepsilon$ strictly larger than $1$ and all finitely many ratios $c / \operatorname{rad}(abc)^{1+\varepsilon}$ among the exceptions.

### 2.2 Concrete Examples and Why the Exponent $1 + \varepsilon$ Is Sharp

Two elementary infinite families (noted in `openai/math`'s `paper.pdf`, Section 1, p. 1, and checked arithmetically here) prove that the exponent $1 + \varepsilon$ cannot be lowered to $1$ — neither with constant $1$ nor with any fixed multiplicative constant:

| Triple $(a, b, c)$ | Prime factors of $abc$ | $\operatorname{rad}(abc)$ | $c / \operatorname{rad}(abc)$ | Quality $q(a,b,c)$ |
| --- | --- | ---: | ---: | ---: |
| $(1, 1, 2)$ | $2$ | $2$ | $1.000000$ | $1.000000$ |
| $(1, 8, 9)$ | $2, 3$ | $6$ | $1.500000$ | $1.226294$ |
| $(1, 80, 81) = (1, 3^4-1, 3^4)$ | $2, 3, 5$ | $30$ | $2.700000$ | $1.292030$ |
| $(1, 6560, 6561) = (1, 3^8-1, 3^8)$ | $2, 3, 5, 41$ | $1230$ | $5.334146$ | $1.235303$ |
| $(1, 43046720, 43046721) = (1, 3^{16}-1, 3^{16})$ | $2, 3, 5, 17, 41, 193$ | $4{,}035{,}630$ | $10.666667$ | $1.155623$ |
| $(2, 3^{10} \cdot 109, 23^5) = (2, 6436341, 6436343)$ | $2, 3, 23, 109$ | $15{,}042$ | $427.891437$ | $1.629912$ |

- **No exponent below $1$:** Taking $(a, b, c) = (1, 2^m - 1, 2^m)$ gives $\operatorname{rad}(abc) = 2 \cdot \operatorname{rad}(2^m - 1) \le 2(2^m - 1) < 2c$, so $c / \operatorname{rad}(abc) > 1/2$ for all $m \ge 1$. If $c \le K \operatorname{rad}(abc)^\alpha$ held for some $\alpha < 1$, then $c^{1-\alpha} < 2^\alpha K$, contradicting $c = 2^m \to \infty$.
- **No fixed constant at exponent $1$:** For $m = 2^j$ ($j \ge 1$), repeated squaring shows $2^{j+2} \mid 3^{2^j} - 1$ (since $3^2 - 1 = 8$, and each squaring multiplies $3^{2^r} - 1$ by $3^{2^r} + 1 \equiv 2 \pmod{4}$). Thus $\operatorname{rad}(3^m - 1) \le (3^m - 1)/2^{j+1} < 3^m / 2^{j+1}$, and for $(1, 3^m - 1, 3^m)$,
  $$\operatorname{rad}(abc) = 3 \cdot \operatorname{rad}(3^m - 1) < \frac{3 \cdot 3^m}{2^{j+1}} \implies \frac{c}{\operatorname{rad}(abc)} > \frac{2^{j+1}}{3} \xrightarrow{j\to\infty} \infty.$$
- **Baseline ratio at $(1, 1, 2)$:** For any $\delta > 0$, the ratio $c / \operatorname{rad}(abc)^{1+\delta}$ at $(1, 1, 2)$ equals $2 / 2^{1+\delta} = 2^{-\delta}$. That exact value anchors `EffectiveABC.strict_cutoff`.

### 2.3 Mathematical Context

In the function-field analogue, the **Mason–Stothers theorem** (1981, 1984) holds cleanly with $\varepsilon = 0$: for coprime nonzero $f, g, h \in \mathbb{C}[t]$ with $f + g = h$ not all constant, $\max(\deg f, \deg g, \deg h) \le \#\{\alpha \in \mathbb{C} : (fgh)(\alpha) = 0\} - 1$, proved in three lines from the Wronskian $f'g - fg'$. Over $\mathbb{Z}$, no ordinary derivation exists, so earlier unconditional results fell far short of a polynomial bound in $r = \operatorname{rad}(abc)$: Stewart–Tijdeman (1986) obtained $\log c \ll r^{15}$, Stewart–Yu (1991, 2001) reached $\log c \ll r^{1/3} (\log r)^3$ via linear forms in logarithms, and more recently Pasten (2024, 2026) and Zhang (Nov 2026) obtained subexponential bounds (with Pasten 2026 citing $\log \log c \ll (\log r) / \log \log r$).

Mochizuki (2021) proposed a proof via inter-universal Teichmüller (IUT) theory, whose Corollary 3.12 of Part III remains disputed following Scholze–Stix (2018) and Mochizuki's reply (2018). OpenAI's manuscript explicitly states that its proof is independent of IUT theory.

---

## 3. Exact Formal Statement Alignment

### 3.1 `openai/math` (`ClassicalABC.lean`) vs. `FormalConjectures` (`ABC.lean`) vs. `JSP-000010`

The catalog entry [`JSP-000010`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/catalog-0001-0100.md#JSP-000010) asks:

> *For coprime positive integers summing to a third, and any positive error exponent, are there only finitely many cases where the third exceeds the radical of their product raised to one plus that exponent?*

Below are the core definitions and theorem statements from [`lean/ComparatorChallenges/ClassicalABC.lean`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ClassicalABC.lean) (blob SHA `d8cb73a220546e9d30838755995eaf64360bcd83`, identical at commits `0a7d702ba75d`, `d8a83e95f278`, and `25d68c071b48`; Apache-2.0):

```lean
namespace OAI.NumberTheory.ABC

/--
The radical of `n` is the product of the distinct prime factors of `n`.
-/
def radical (n : ℕ) : ℕ := n.primeFactors.prod id

/--
Quality `q(a, b, c)` of the triple `(a, b, c)` is defined as `q(a,b,c) = log (c) / log (rad(abc))`.
-/
noncomputable def quality (a b c : ℕ) : ℝ := (c : ℝ).log / (radical <| a * b * c : ℝ).log

theorem abc (ε : ℝ) (hε : 0 < ε) :
    {(a, b, c) : ℕ × ℕ × ℕ | 0 < a ∧ 0 < b ∧ 0 < c ∧ ({a, b, c} : Set ℕ).Pairwise Nat.Coprime ∧
    a + b = c ∧ (radical <| a * b * c : ℝ)^(1 + ε) < c}.Finite := by
  sorry

theorem abc.variants.lt_constant_mul (ε : ℝ) (hε : 0 < ε) : ∃ K,
    ∀ (a b c : ℕ), 0 < a → 0 < b → 0 < c → ({a, b, c} : Set ℕ).Pairwise Nat.Coprime → a + b = c →
    c < K * (radical <| a * b * c : ℝ)^(1 + ε) := by
  sorry

theorem abc.variants.quality (ε : ℝ) (hε : 0 < ε) :
    {(a, b, c) : ℕ × ℕ × ℕ | 0 < a ∧ 0 < b ∧ 0 < c ∧ ({a, b, c} : Set ℕ).Pairwise Nat.Coprime ∧
    a + b = c ∧ quality a b c > (1 + ε)}.Finite := by
  sorry

end OAI.NumberTheory.ABC
```

Direct `diff -u` comparison against [`FormalConjectures/Wikipedia/ABC.lean`](https://github.com/google-deepmind/formal-conjectures/blob/dafc97c41c5b3807281840878d096534769e7876/FormalConjectures/Wikipedia/ABC.lean) (identical on `main` at `5f2098d5aa44`, 2026-12-23) shows **exact semantic and syntactic identity** of every definition and theorem signature:

| Element | `openai/math` (`ClassicalABC.lean`) | `FormalConjectures` (`Wikipedia/ABC.lean`) | Difference |
| --- | --- | --- | --- |
| Import | `public import Mathlib` | `public import FormalConjecturesUtil` | Packaging only |
| Namespace | `OAI.NumberTheory.ABC` | `ABC` | Namespace rename only |
| `radical` | `n.primeFactors.prod id` (L35) | `n.primeFactors.prod id` (L33) | Identical (docstring typo "denoted" dropped) |
| Unit tests | omitted | `radical_16`, `radical_17`, `radical_12` (L36–52) | Tests only |
| `quality` | `(c : ℝ).log / (radical <| a * b * c : ℝ).log` (L40) | identical (L57) | Identical |
| `abc` | L46–49 | L63–66 (plus `@[category research open, AMS 11]`) | Identical statement type |
| `abc.variants.lt_constant_mul` | L55–58 | L72–75 | Identical statement type |
| `abc.variants.quality` | L64–67 | L81–84 | Identical statement type |
| License notice | Apache-2.0 (`This file was modified.`) | Apache-2.0 (2025) | Same license |

### 3.2 Formalization Edge Case: `({a, b, c} : Set ℕ).Pairwise Nat.Coprime` When $a = b$

If $a = b$, the set `{a, b, c}` collapses to `{a, c}`, so `Pairwise Nat.Coprime` directly supplies `Nat.Coprime a c` rather than `Nat.Coprime a b`. In `OAI/NumberTheory/ABC/Main.lean` (lines 51–53), the proof handles this cleanly: since $b > 0$ and $a + b = c$, $a \ne c$ always holds, so `hp` yields `Nat.Coprime a c`; rewriting `c = a + b` and applying `Nat.coprime_self_add_right` immediately recovers `Nat.Coprime a b` (and forces $a = b = 1, c = 2$). No case is missed.

### 3.3 Comparison of `EffectiveABC.lean` vs. Manuscript Theorem A

A careful committee audit must distinguish the explicit constants in the prose manuscript from those actually proved in Lean:

| Source | Constant / Statement | Tower height | Notes |
| --- | --- | :---: | --- |
| `paper.pdf` Theorem A (1.1) | $c \le \max\{\operatorname{tow}_6(10^{15}(1 + \lceil 1/\varepsilon \rceil)),\ \operatorname{rad}(abc)^{1+\varepsilon}\}$ | 6 | Prose references Vojta paper Appendix A, Theorem A.1 |
| `Effective/Statement.lean` (`EffectiveABC.lean`) | `eta δ := δ / (1 + 2*δ)`, `wittLength η := 2 ^ ⌈64000 / η⌉₊`, `digitCount η := 2 ^ (wittLength η ^ 50)`, `heightThreshold η := 2 ^ (digitCount η ^ 3)`, `cutoff δ := 3 ^ heightThreshold (eta δ)`; `(c : ℝ) ≤ (cutoff δ : ℝ) * (radical (a*b*c) : ℝ) ^ (1 + δ)` | 4 (base 2, 2, 2, 3) | Proved directly in Lean with zero external assumptions |
| `paper.pdf` Theorem D (§13.1, App. A) | At most $\exp(\exp(\exp(10^{12}/\eta)))$ exceptional dyadic intervals $I_j = [2^{2^j}, 2^{2^{j+1}})$ | 3 | Underlying direct proof matches `ClassicalABC`'s `Forbidden` list bound; exact bound is not separately exported in `ClassicalABC.lean` |
| `ClassicalABC.lean` | Non-effective `abc`, `lt_constant_mul`, `quality` | — | Deliberately discards the effective height threshold in `Rational/Deduction.lean` (`of_forbidden`) |
| `SharpHigherABC.lean` | Bounded relative coordinate-ratio degree zero-sum tuples in $E/F$, returning homogeneous $P \in \mathbb{Q}[X_1,\dots,X_n]$ with $n=2 \Rightarrow P = 1$ | — | Related to Theorem B's moving binary forms, stated in Vojta-unbounded tuple form (`tupleHeight a ≤ (1 + ε) * (radical a + charge F E) + C * cost u F`) |

Note also that `EffectiveABC.lean` proves `primrec_maximizers` and `primrec_optimum`: for rational $\delta = p/q > 0$, `winners p q` lists all globally maximizing triples below `cutoff δ`, `maximumPower p q` outputs the exact rational `optimum δ ^ q`, and `dyadic` outputs `⌊optimum δ * 2 ^ n⌋₊` for every $n$. Both `paper.pdf` (p. 60) and `Effective/Statement.lean` (line 19) explicitly note that the astronomical cutoff renders literal execution impractical; the result is a theorem of computability (primitive recursiveness), not a practical search algorithm.

---

## 4. Architecture of OpenAI's Proof (Mapped to `OAI/NumberTheory/ABC/*`)

### 4.1 High-Level Dual-Route Map

`openai/math` family 383 contains **two** distinct Lean proofs of integer *abc*, sharing Witt-vector and counting infrastructure (`ABC.Count`, `ABC.Witt`, `Transcendence.Tensor`, `ExtendedRiemannHypothesis.Price`) while diverging at the target-selection stage:

```mermaid
flowchart TD
    subgraph Classical["Route 1: Direct Proof (ClassicalABC — 507 modules, 104,499 lines)"]
        C1["Rational.ProbesGrouping / ProbesMain\n(bounded-exponent factors G_{x,e}, base ⌈exp(H/k)⌉)"]
        C2["Count.Main + Zero.Main + Vanishing.Target/Stability\n(Witt coordinates: two weights, degree p^j & energy j·p^j)"]
        C3["Rational.Residual + Rational.Split\n(separate Witt ξ_0^P from ordinary Taylor u)"]
        C4["Rational.Assembly -> Rational.Forbidden\n(well-spaced list of bad triples; Scale.lean)"]
        C5["Polar + Decoder.Main\n(n-channel signed sums, Koszul bound, robust decoder)"]
        C6["Transport.BoxMain + Transport.ExpansionMain\n(rational Hermite interpolation, common input)"]
        C7["Assembly.assembly\n(unconditional transport from forbidden probes)"]
        C8["HeightPrice.Close + Cost.Main\n(adelic tensor functional, distinguished-position jump)"]
        C9["FiniteObstruction.finite_obstruction\n(Assembly.reduction Cost.no_transport)"]
        C10["Rational.Deduction.of_forbidden\n(OAI.NumberTheory.ABC.Main: abc, lt_constant_mul, quality)"]
    end

    subgraph Effective["Route 2: Three-Marked Line (EffectiveABC — 569 modules, 117,320 lines)"]
        E1["Count.Main + Effective.Line.Nonvanishing\n(Frobenius comparison, valued zero & derivative estimate,\nspan identity, degree restoration)"]
        E2["Effective.Fold.SimultaneousTransport\n(single prescribed target + auxiliary primes ℓ: D_ℓ ≡ S_1 - S_2 mod ℓ^b)"]
        E3["Effective.Price.RepeatedTarget\n(price obstruction against auxiliary-block tensor U)"]
        E4["Effective.one_target\n(Assembly.criterion_of_transport)"]
        E5["Effective.log_radical_bound\n(heightThreshold η ≤ log c ⇒ (1-η) log c < log rad)"]
        E6["Effective.EffectiveBound + OptimalSearch\n(explicit_abc_bound, strict_cutoff, optimal_multiplier,\nprimrec_maximizers, primrec_optimum)"]
    end

    C1 --> C4
    C2 --> C3
    C3 --> C4
    C5 --> C7
    C6 --> C7
    C7 --> C9
    C8 --> C9
    C9 --> C10
    C4 --> C10

    E1 --> E5
    E2 --> E4
    E3 --> E4
    E4 --> E5
    E5 --> E6
```

### 4.2 Stage-by-Stage Walkthrough of the Direct Proof (`ClassicalABC`)

Every step below corresponds directly to `paper.pdf` (§§2–12) and the verified Lean module tree (`drew_abc_modules.txt` at commit `d8a83e95f278`):

1. **Contradiction setup & finite-list reduction (`Rational/Deduction.lean`, `Rational/ListBound.lean`, `Rational/Assembly.lean`):**
   Suppose `lt_constant_mul` fails at some $\varepsilon > 0$. Set $\eta = \varepsilon/(1+\varepsilon)$, $H = \log c$, and $R = \log \operatorname{rad}(abc)$. Then triples with $R \le (1-\eta)H$ occur at arbitrarily large heights, so for any finite length $M$ and separation factor $\Lambda > 1$ one can greedily select a well-spaced list $H_1 \ge H_{\min}$, $H_{i+1} \ge \Lambda H_i$ (`Rational.Spaced`). `Rational.of_forbidden` proves `Forbidden → Conjecture`, deliberately throwing away the effective height bound.

2. **Bounded-exponent factorization & digit encoding (`Rational/ProbesGrouping.lean`, `Rational/Form.lean`, `Rational/Probes*.lean`):**
   Dividing each prime exponent by a fixed integer $E$ with remainder repackages every entry $x \in \{a, b, c\}$ as
   $$x = \prod_{e=1}^{E} G_{x,e}^e, \qquad \sum_{x,e} \log G_{x,e} \le R + \frac{3H}{E}.$$
   Lean's `Probes.group_powers` proves this cleanly for any commutative monoid, and `Probes.exists_factors` yields `∑ x, log (G.g x) ≤ log (radical n) + log n / E`. Expanding each $G_{x,e}$ in base $\lceil \exp(H/k) \rceil$ produces a small integer tuple $z_i$ of bounded length $f \le F$ with $\|z_i\|_\infty \le \exp(2H_i/k)$. Passing to a sublist of constant digit-length code (`const_sublist`) puts all triples on a single polynomial `Form`.

3. **Two-weight Witt-vector vanishing (`Witt/*`, `Count/*`, `Zero/*`, `Vanishing/*`):**
   At a large prime $p$ and Witt length $s \ge 2$ (setting $P = p^{s-1}$; Lean uses $s \ge 10^6$ in `Obstruction.lean` and $S \ge 10^{10}$ in `Scale.lean`), the $s$ coordinates of a $p$-typical Witt vector carry *two* weights: degree weight $p^j$ and energy weight $j p^j$ for $0 \le j < s$. Under a bounded energy budget in two Witt variables, a dimension count (`Count.Main`) zeroes out coefficients whose directional degree falls far below half the budget simultaneously in the three directions $X$, $Y$, and $X + Y$. Substituting an $e$-th power $V^e$ multiplies the directional lower bound by $e$ without raising the energy bound, forcing excess multiplicity in the base coordinate $V_0$ that pays for the arithmetic saving $(x/\operatorname{rad}(x))^{T/2}$ while canceling the small summand $a$ at infinity. `Zero.Main` and `Vanishing.Target` guarantee nonvanishing at a chosen target outside at most `exclusions = (8 * P.s ^ 6) ^ (2 ^ P.s)` bad labels (`Rational/ListBound.lean`).

4. **Separating Witt jets from ordinary Taylor coordinates (`Residual/*`, `Split/*`, `Rational/Residual.lean`, `Rational/Split.lean`):**
   Comparing the Witt base variable $(z_0 + \xi_0)^P$ with an ordinary variable $z_0 + u$ via $(z_0 + \xi_0)^P - (z_0 + u) = \xi_0^P - u$ keeps at most $\lfloor \rho T \rfloor$ powers of $\xi_0^P$ and $\lfloor \rho T \rfloor$ powers of $u$. The ordinary Taylor coefficients form three integral probe matrices $S_{i,1}, S_{i,2}, S_{i,3}$ per triple (with disjoint row supports and full rank $d$), satisfying the local saving
   $$\sum_v n_v \min_{1 \le \ell \le 3} \log \|S_{i,\ell}\|_v \le -\zeta T H_i, \qquad \log \max_\ell \|S_{i,\ell}\|_v \le 3 T H_i \ (v \mid \infty),$$
   while the Witt remainder supplies the polynomial matrix $G$ over $\mathbb{F}_p$ of weighted degree at most $C_* T P$ satisfying `G (S_{i,1} - S_{i,ℓ}) ≡ 0` at every $z_i$ and `G S_{i*,1} ≡ I` at the target $i_*$, through jet weight $\rho T P$ (`Seed.Certified` in `Obstruction.lean`).

5. **Polarization & robust packet decoding (`Polar/*`, `Decoder/*`):**
   Because $G$ may depend on the prime $p$, the proof must lift these congruences to a characteristic-zero obstruction that works for arbitrarily large $p$. `Polar` encodes each digit tuple by $n$ signed sums (channels), extending the jet identities in all directions with per-channel degree $O(1/n)$ via a Koszul complex. `Decoder` places each channel value in the center of an upper unitriangular group over Witt vectors, builds "packets" of low-order Taylor functionals at translated "masks," and turns the polynomial certificate into a linear decoder that kills all probe differences and recovers the target's first probe even when a small fraction $\beta$ of channel packets are replaced by arbitrary vectors.

6. **Rational packet transport (`Transport/*`, `Assembly/*`):**
   `Transport.BoxMain` and `Transport.ExpansionMain` generate the central translations from elementary moves via rational Hermite interpolation matrices fixed in characteristic zero before $p$ is chosen. Errors across all labels vanish on a common subspace of small codimension, bounding their joint rank independently of the list length $N$. `Assembly.assembly` turns `Seed.GivesProbes` unconditionally into transport data (`Assembly.Spec`).

7. **Adelic tensor geometry & price jump (`HeightPrice/*`, `Cost/*`):**
   Built on OpenAI's companion *Adelic comparison for tensors and Hodge filtrations* and *Euclidean geometry in the asymptotic spectrum of tensors* (note the cross-namespace import of `OAI.NumberTheory.ExtendedRiemannHypothesis.ColdPrice` in `Cost/Main.lean` — 45 modules!), tensors are placed at four points in an auxiliary Euclidean plane: two holding transport row/column indices and two holding mask copies. Adding triples one by one while recording the summand index only at the row point $M$ bounds the total price increase independently of $N$. For large $N$, some step $U \to U'$ increases the functional by at most $1/m_*$. Forming $X_m$ by inserting the target's first probe $C$ into each of the $m$ slots of $U^{\otimes(m-1)}$ yields an upper bound $P(X_m) \le m P(U) + O(1)$ (with error independent of $m, m_*$) from the local saving and height separation (`Cost.boundSpec`). Conversely, reducing modulo large $p$ and applying the decoder at a shared test index produces a direct-sum lower bound whose gain exceeds the constant (`Cost.price_jump`), proving `Cost.NoTransport` and hence `finite_obstruction`.

#### Concrete Scale Constants in Lean (`OAI/NumberTheory/ABC/Scale.lean`)

| Symbol | Lean definition | Role |
| --- | --- | --- |
| `S` | `10 ^ 10 ≤ S` | Master scale (upper-bounding Witt length `s`) |
| `Cstar` | `σ.S ^ 2` | Certificate weighted-degree factor |
| `rho` | `1 / σ.S ^ 3` | Jet radius factor |
| `zeta` | `1 / σ.S` | Local saving factor |
| `B` | `σ.S ^ 200` | Input mask budget |
| `mstar` | `⌈exp (100 * σ.n * σ.B)⌉₊` | Maximum tensor power for target testing |
| `separation` | `1 + 64 * σ.mstar / σ.zeta` | Height separation ratio $\Lambda$ |
| `N` | `⌈exp (1000 * σ.n * σ.B)⌉₊` | Selected list length |
| `gamma`, `a`, `beta`, `lam`, `kappa`, `cmask` | `S⁻³`, `S⁻⁷`, `S⁻¹⁰`, `S⁻⁵`, `S¹¹`, `S²⁰` | Polarization, packet aperture, error tolerance, leakage, and mask multipliers |

### 4.3 How `EffectiveABC` Eliminates the Multiple-Triple List

In `paper.pdf` §13.2 and `OAI/NumberTheory/ABC/Effective/Main.lean`, a **single** triple $(a, b, c)$ with $\log c \ge \text{heightThreshold}(\eta)$ suffices:

- `Effective.Line.Nonvanishing` (`Line/Nonvanishing.lean`) combines `Count.auxBound` with Frobenius comparison, a valued zero estimate, a derivative estimate, the span identity, and degree restoration on $\mathbb{P}^1 \setminus \{0, 1, \infty\}$.
- `Effective.Fold.SimultaneousTransport` builds integral matrices $D_\ell$ with small entries at many auxiliary primes $\ell$ satisfying $D_\ell \equiv S_1 - S_2 \pmod{\ell^b}$, replacing the earlier triples in $U$.
- `Effective.Price.RepeatedTarget` derives the same price jump contradiction against $U$, yielding `Effective.one_target` and `Effective.log_radical_bound`.
- `Effective.EffectiveBound` and `Effective.OptimalSearch` convert `log_radical_bound` into `explicit_abc_bound`, `strict_cutoff`, `optimal_multiplier`, `primrec_maximizers`, and `primrec_optimum`.

### 4.4 Shared Repository Footprint (`drew_abc_modules.txt`, 1,189 modules)

| Namespace prefix | Modules | Role in family 383 |
| --- | ---: | --- |
| `OAI.NumberTheory.Transcendence.*` | 468 | Polynomial action, tensor geometry, shared algebra, arithmetic helpers |
| `OAI.NumberTheory.Vojta.*` | 333 | `SharpHigherABC` and `MinimalFourTermException` |
| `OAI.NumberTheory.ABC.*` | 330 | Direct proof (`ClassicalABC`) and effective proof (`EffectiveABC`) |
| `OAI.NumberTheory.ExtendedRiemannHypothesis.Price.*` | 45 | Shared adelic tensor price functional (`ColdPrice`) |
| `OAI.LinearAlgebra.*`, `OAI.RingTheory.*`, `OAI.MeasureTheory.*` | 13 | Determinants, Bruhat/unitriangular matrices, log valuations, weak limits |
| **Total (all 4 challenges)** | **1,189** | **248,201 lines of Lean (203,898 nonblank)** |

Per-challenge transitive closure sizes reported by Sutherland: `ClassicalABC` — 507 modules / 104,499 lines; `EffectiveABC` — 569 modules / 117,320 lines; `SharpHigherABC` — 883 modules / 192,941 lines; `MinimalFourTermException` — 850 modules / 177,368 lines.

---

## 5. Worked Diophantine Consequences via `ClassicalABCBridge.lean`

Andrew Sutherland's [`ClassicalABCBridge.lean`](https://math.mit.edu/~drew/bridges/ClassicalABCBridge.lean) (compiled 2026-12-17 against Lean v4.34.1 / Mathlib `d13f23b7`, cross-checked against OpenAI's challenge file by [`CrossCheck.lean`](https://math.mit.edu/~drew/bridges/CrossCheck.lean)) proves **eight** declarations marked open in `google-deepmind/formal-conjectures` at commit `dafc97c4` from the single hypothesis `OAI.NumberTheory.ABC.abc.variants.lt_constant_mul`.

All eight proofs convert `lt_constant_mul` at $\varepsilon = 1/N$ into the integer inequality `Core N K`:
$$c^N \le K \cdot \operatorname{rad}(abc)^{N+1} \qquad (\gcd(a,b) = 1,\ a + b = c),$$
and extend to non-coprime sums $u + v = w$ via `Core.general` by factoring out $g = \gcd(u, v)$, giving $w^N \le K \cdot (\operatorname{rad}(u'v'w') \cdot g)^{N+1}$.

| Bridge theorem | Formal Conjectures target | Statement | `Core` parameter $N$ & decisive bound |
| --- | --- | --- | --- |
| `fc_fermat_catalan` | `FermatCatalanConjecture.fermat_catalan` (`Wikipedia/FermatCatalanConjecture.lean`) | Finitely many coprime triples $(a^m, b^n, c^k)$ with $a^m + b^n = c^k$ and $\frac{1}{m}+\frac{1}{n}+\frac{1}{k} < 1$ | $N = 42$: `exponent_gap` forces $\frac{1}{m}+\frac{1}{n}+\frac{1}{k} \le \frac{41}{42}$, hence $(abc)^{42} \le C^{41}$ and $C = c^k \le K^{42}$ |
| `fc_pillais_conjecture` | `Catalan.pillais_conjecture` (`Wikipedia/Catalan.lean`) | For fixed $a,b,c > 0$, finitely many $(x,y,m,n)$ with $x,y,m,n > 1$, $(m,n) \ne (2,2)$, and $ax^n - by^m = c$ | $N = 6$: `pillai_bound` forces $6(m+n) \le 5mn$, hence $(xy)^6 \le X^5$ and $X = ax^n \le (K(cba)^7)^6$ |
| `fc_weak_hall_conjecture` | `Hall.weak_hall_conjecture` (`Wikipedia/Hall.lean`) | For every $\varepsilon > 0$, $\exists C > 0$ such that $|y^2 - x^3| > C |x|^{1/2 - \varepsilon}$ for all $x, y \in \mathbb{Z}$ with $y^2 \ne x^3$ | $N = \lceil 3/\varepsilon \rceil + 5$: sign-case `hall_nat` gives $X^{3(N-5)} \le K^6 D^{6(N+1)}$; take $6(N+1)$-th roots with $C = 1/(2K)$ |
| `fc_erdos_936_two_pow_add_one` | `Erdos936.erdos_936.variants.two_pow_add_one` (`ErdosProblems/936.lean`) | $2^n + 1$ is powerful only for finitely many $n$ | $N = 2$: `le_of_powerful` yields $c \le K^2 R^6$ with $R = \operatorname{rad}(2^n) \le 2$ |
| `fc_erdos_936_two_pow_sub_one` | `Erdos936.erdos_936.variants.two_pow_sub_one` (`ErdosProblems/936.lean`) | $2^n - 1$ is powerful only for finitely many $n$ | $N = 2$: `le_of_powerful` yields $2^n \le K^2 \cdot 2^6$ |
| `fc_erdos_936_factorial_add_one` | `Erdos936.erdos_936.variants.factorial_add_one` (`ErdosProblems/936.lean`) | $n! + 1$ is powerful only for finitely many $n$ | $N = 2$: $\operatorname{rad}(n!) \le 4^n$ (`primorial_le_four_pow`), giving $n! + 1 \le K^2 \cdot 4^{6n}$ |
| `fc_erdos_936_factorial_sub_one` | `Erdos936.erdos_936.variants.factorial_sub_one` (`ErdosProblems/936.lean`) | $n! - 1$ is powerful only for finitely many $n$ | $N = 2$: same bound, $n! \le K^2 \cdot 4^{6n}$ |
| `fc_erdos_977_factorial` | `Erdos977.erdos_977.variants.factorial` (`ErdosProblems/977.lean`) | $P(n! + 1) / n \to \infty$, where $P$ is the largest prime factor | $N = 2$: if $P(n!+1) \le Mn$, then $\operatorname{rad}(n!(n!+1)) \le 4^{n+Mn}$, forcing $(n!)^2 \le K \cdot 4^{3(1+M)n}$, impossible for large $n$ |

**Important limits noted in `bridges/index.html`:**
- **Weak Hall only:** The original Hall conjecture with exact exponent $1/2$ (no $-\varepsilon$) does **not** follow from classical `abc`.
- **Beal conjecture:** Classical `abc` implies at most *finitely many* coprime counterexamples to Beal's conjecture (all exponents $\ge 3$ satisfy $\frac{1}{p}+\frac{1}{q}+\frac{1}{r} \le 1$, and indeed with $p,q,r \ge 3$ except $(3,3,3)$ which is impossible by FLT, $\frac{1}{p}+\frac{1}{q}+\frac{1}{r} < 1$); it does **not** rule out finitely many counterexamples without separate checking. (For context, `lsernau/abc-lean` explicitly formalizes `beal_finite` and `fermatLastTheoremFor_of_lt` for $n > 2^{2^{89}} + 6$, not full Beal or full FLT.)
- **Prior Formal Conjectures note:** Sutherland notes that Formal Conjectures itself already records an earlier Lean proof that `abc` implies the statement on $n! + 1$ (`Erdos977`).
- **Mathlib pinning:** `CrossCheck.lean` compiles copied Formal Conjectures statements against the proofs' Mathlib (`d13f23b7`), not against the Mathlib pinned by `google-deepmind/formal-conjectures`.
- **Axioms:** All eight bridge theorems print `[propext, Classical.choice, Quot.sound]` (`ClassicalABCBridge.log`).

---

## 6. Independent Verification Summary and Caveats

### 6.1 Andrew Sutherland's Verification of `openai/math` Family 383 (2026-12-15)

Environment: 192-core AWS machine (AMD EPYC 9R45, 370 GB RAM), Lean `v4.34.1` (`5045d0056413`), Mathlib `d13f23b723b8`, sandboxed with no network access during every proof-execution step.

| Check | Result | Details (`ClassicalABC` / Whole Family 383) |
| --- | :---: | --- |
| Sandboxed build (Lean `v4.34.1`) | **pass** | 297 s; 0 errors, 0 panics; source tree unchanged |
| Pristine Mathlib identity | **pass** | 8 SAME package directories |
| Challenge compilation vs. pristine Mathlib | **pass** | 11 `sorry` warnings (4 challenge files), 0 errors |
| `#print axioms` (all 11 theorems) | **pass** | Exactly `[propext, Classical.choice, Quot.sound]` |
| `leanchecker` module replay (Lean `v4.34.1`) | **pass** | 1,189 / 1,189 modules accepted, 0 failed (209 s) |
| `lean4lean` module replay (`lean4lean-v434-dupskip`) | **pass** | 1,189 / 1,189 modules accepted, 0 failed (151 s) |
| `con-leche --olean --compare` (`ClassicalABC`) | **pass** | 762,015 challenge decls; 3 theorems justified by 512,042 solution decls |
| `con-leche --compare` on exports (`ClassicalABC`) | **pass** | exit 0, 8 s |
| `con-ron --compare` on exports (`ClassicalABC`) | **pass** | exit 0, 10 s |
| `con-leche` (Lean `v4.36.0` bundle) (`ClassicalABC`) | **pass** | exit 0, 25 s |
| `con-ron` (bundled) (`ClassicalABC`) | **pass** | exit 0, 1 min 10 s |
| `nanoda` (bundled) (`ClassicalABC`) | **pass** | exit 0, 19 s (run despite `"enable_nanoda": false` in OpenAI's config) |
| Lean default kernel (`v4.36.0 leanchecker --from-export`) | **pass** | exit 0, 2 min 37 s |
| Lean paranoid kernel (`leanchecker-paranoid`) | **pass** | exit 0, 2 min 54 s |
| `lake comparator` (`v4.36.0`, 5 kernels) | **pass** | `"Your solution is okay!"`, exit 0, 7 min 14 s |
| Standalone Comparator (`v4.34.0`, built with `v4.34.1`) | **pass** | `"Your solution is okay!"`, exit 0, 3 min 28 s |

`EffectiveABC`, `SharpHigherABC`, and `MinimalFourTermException` likewise pass every runnable check (all logs archived at [`math.mit.edu/~drew/abc/`](https://math.mit.edu/~drew/abc/)).

**Uncompressed export SHA-256 hashes for `ClassicalABC`:**
- `ClassicalABC.challenge.ndjson` (70,445,404 bytes): `9c063eedc5c913804849eeecfa92b308abe70257da62f5ff88a634d26d1b1a08`
- `ClassicalABC.solution.ndjson` (920,430,309 bytes): `cc285f15a6f4141e1078a8e87a9182932f175a30af24362ebade5f63fd496f3c`

**Commit-to-commit invariance:** Between `0a7d702ba75d` (2026-12-12) and `d8a83e95f278` (2026-12-15), only `MinimalFourTermException.lean` changed among the four ABC challenges (for auxiliary instance unification). `OAI/NumberTheory/ABC/Witt/Shape.lean` was added in `d8a83e95f278`, outside `drew_abc_modules.txt` (verified absent from the 1,189-module closure). Between `d8a83e95f278` and `25d68c071b48` (2026-12-20, `main`), GitHub's compare API reports **0 changed files** matching `ABC`, `abc`, or `383`.

### 6.2 Verification Caveats and Honest Gaps

1. **Source scan findings (`logs/scan.txt`):** Across 1,189 modules (248,201 lines), there are **0** occurrences of `axiom`, `sorry`, `native_decide`, `unsafe`, `implemented_by`, `@[extern`, `#eval`, `run_cmd`, `run_tac`, `#exit`, `ofReduceBool`, `decide +kernel`, `debug.skipKernelTC`, or `IO`. There are **7** lexical matches for `\badmit\b`, plus 6 `initialize`, 33 `elab`, 40 `macro`, 48 `syntax`, 147 `notation`, 8 `opaque`, and 49 `set_option`. Because `#print axioms` reports only `[propext, Classical.choice, Quot.sound]` and both `leanchecker` and `lean4lean` accept all 1,189 modules, none of the 11 target theorems depends on any `admit` or extra axiom (the export checkers recheck kernel terms directly, ignoring metaprogramming).
2. **`lean4lean` export-reader incompatibility:** The `lean4lean` binary bundled with Lean `v4.36.0` could not parse Lean `v4.34` exports (`"unknown constant"`). Sutherland compensated with the full per-module `lean4lean-v434-dupskip` replay (1,189 / 1,189 accepted).
3. **`enable_nanoda: false`:** OpenAI's [`ClassicalABC.json`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ClassicalABC.json) sets `"enable_nanoda": false`; Sutherland ran `nanoda` regardless and it passed in 19 s.
4. **Human reading vs. machine verification:** No human review has audited all 248,201 lines of Lean or checked line-by-line correspondence between the 82-page `paper.pdf` and every Lean lemma. While `ClassicalABC`'s statement matches the textbook Masser–Oesterlé conjecture verbatim, the manuscript's Theorem A (`tow_6`) differs from `EffectiveABC.lean`'s 4-tower `cutoff δ`, and Theorem B/C in prose are not formalized identically to `SharpHigherABC.lean`.
5. **Local reproduction:** This exposition did **not** re-run the Lean build locally (the solution export alone is 920 MB uncompressed and requires ~192-core compute or hours of build time); all verification figures cite Sutherland's published logs directly.
6. **MathDB page automated check blocked:** Automated `curl` requests to `https://mathdb.com/p/316096/abc-conjecture` and `https://mathdb.com/about` returned HTTP `403` (anti-bot gate). Statement confirmation relies on `TheJustinSunPrize/awards` [`problems/mathdb-pilot.json`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/mathdb-pilot.json) (checked `2026-10-12`); live page inspection must be done manually in a browser.

---

## 7. Parallel Independent Developments and Priority Context

A committee-grade exposition must situate `openai/math` accurately within the December 2026 timeline:

| Date (UTC) | Event / Artifact | Verification Status | Relevance to `JSP-000010` |
| --- | --- | --- | --- |
| **2026-12-07** | Levent Alpöge announced Claude-assisted proofs of *abc* over number fields and related problems, posting statements-only archive (`alpo.ge/statements_only.tar.gz`) | Statements-only archive on Dec 7; subsequent proof release verified by Sutherland on **2026-12-16** ([`math.mit.edu/~drew/alpoge-anon-claude/`](https://math.mit.edu/~drew/alpoge-anon-claude/)) | Earlier public announcement noted explicitly in `openai/math` `history.md` and `paper.pdf` §1.5 |
| **2026-12-11 / 12-12** | OpenAI manuscript dated 2026-12-11; committed in `openai/math` PR #8 (`0a7d702ba75d`, `2026-12-12T17:28:30Z`) | Verified via byte-identity with `d8a83e95f278` (for `ClassicalABC`, `EffectiveABC`, `SharpHigherABC`) | Primary Lean formalization analyzed in this exposition |
| **2026-12-15** | `openai/math` PR #9 (`d8a83e95f278`, `2026-12-15T07:46:08Z`) fixed auxiliary instance search in `MinimalFourTermException.lean`; Sutherland completed full run (`14:23 UTC`) | **All pass** across Lean default/paranoid, `leanchecker`, `lean4lean`, `con-leche`, `con-ron`, `nanoda`, `lake comparator`, standalone Comparator v4.34.0 | Independent external verification record |
| **2026-12-17** | Sutherland published `ClassicalABCBridge.lean` and `CrossCheck.lean` | **All pass** (8 Formal Conjectures theorems, standard axioms only) | Connects `ClassicalABC` to Fermat–Catalan, Pillai, weak Hall, Erdős 936 & 977 |
| **2026-12-18 / 12-20** | Luke Sernau released [`lsernau/abc-lean`](https://github.com/lsernau/abc-lean/tree/6b1a33c1a32933e35fb9584b09ac00f74f4eea16/) (2,513 modules, 558,981 lines, Lean `v4.36.0`, Mathlib `fc4f59e5`) rewriting AAC proofs; Sutherland completed air-gapped two-VM check (`2026-12-20T00:04 UTC`) | **All pass** (all 287 theorems, 5 full-environment kernels + 6 comparator kernels + 40 AAC bridges) | Shorter readable formalization of the AAC proof line; explicitly includes `abc_explicit` with $K = \exp(2^{2^{12n+89}})$ for $\varepsilon = 1/(n+1)$ |
| **2026-12-20** | `openai/math` PR #10 (`25d68c071b48`, `2026-12-20T01:19:35Z`) | 0 changes to `ABC`/`abc`/`383` files | Confirms `ClassicalABC.lean` unchanged on `main` |

**Priority disclaimer:** This exposition makes **no claim** regarding first-in-time mathematical solution or first-in-time Lean formalization of `JSP-000010`. Under `docs/award-process-mathdb.md`, the `Solution (50%)`, `Lean (30%)`, and `Exposition (20%)` categories are reviewed independently; Exposition requires content review and a committee decision selecting the first satisfactory exposition, with announcement and payment gated on verification of a complete Lean formalization.

---

## 8. Prior `TheJustinSunPrize/awards` Records for `JSP-000010`

All GitHub issues/PRs matching `JSP-000010` in `TheJustinSunPrize/awards` as of 2026-12-25 are **closed**; neither the candidate register nor the award register contains an entry for `JSP-000010`.

| # | Author | Dates | Status | Reason / Note |
| ---: | --- | --- | --- | --- |
| [#2](https://github.com/TheJustinSunPrize/awards/issues/2) | `Federico2014` | 2026-09-12 → 2026-09-17 | Closed | Catalog renumbering PR (historical) |
| [#2058](https://github.com/TheJustinSunPrize/awards/issues/2058) | `dcdreamy-code` | 2026-09-20 → 2026-09-22 | Closed | Old-format submission containing Lean source directly; closed as partial progress |
| [#3025](https://github.com/TheJustinSunPrize/awards/issues/3025) | `dcdreamy-code` | 2026-09-22 → 2026-09-24 | Closed | Old-format submission containing Lean source directly |
| [#5026](https://github.com/TheJustinSunPrize/awards/issues/5026) | `CreizyLabs` | 2026-10-13 → 2026-10-13 | Closed | Closed same day (0 comments) |
| [#5145](https://github.com/TheJustinSunPrize/awards/issues/5145) | `Shinsuke-Hamaji` | 2026-10-27 → 2026-10-30 | Closed | Static review by `Federico2014`: submitted `ABC_IUT.lean` (`0937dfda`) defined a halving-to-zero function and custom `IUTDataLinkResolved` predicate (`reduced_factor = 0`), with no coprime triple quantification, radical, or correspondence theorem |
| [#5511](https://github.com/TheJustinSunPrize/awards/issues/5511) | `Shinsuke-Hamaji` | 2026-10-30 → 2026-11-03 | Closed | Static review by `Federico2014`: revised `ABC_IUT.lean` (`088cff7b`) defined `radical n := n` (false for `n = 12`) and ended `ABC_Conjecture_IUT_Unified` with `∨ True`, proved by `right; trivial` |

These closures illustrate precisely why exact statement alignment (`ClassicalABC.lean` vs. `FormalConjectures/Wikipedia/ABC.lean`) and independent kernel replay are essential before any prize decision.

---

## 9. Transparent AI Authorship and Drafting Disclosures

1. **Mathematical proofs and Lean code in `openai/math`:** Produced by an unnamed internal OpenAI model (per `openai/math/README.md`: on average three hours of ChatGPT Pro thinking compute per result across ~4,000 posed problems; Apache-2.0). OpenAI describes these manuscripts as "raw research data, rather than polished academic papers."
2. **Parallel proofs referenced for context:** Alpöge–Anonymous–Claude proofs and Luke Sernau's rewriting `lsernau/abc-lean` (Apache-2.0, Copyright 2026 Anthropic PBC) state explicitly that the Lean text and comments were written by Claude (AI).
3. **Independent verification runs:** Andrew Sutherland (MIT) explicitly notes that his verification pages (`~drew/abc/`, `~drew/bridges/`, `~drew/alpoge-anon-claude/`, `~drew/abc-lean/`) were written and run with Claude Code (and `SchanuelDiscrepancyBridge`/`FourExponentialsBridge` used Astra).
4. **This exposition article:** Drafted with AI assistance from the fetched primary sources listed in [SOURCES.md](SOURCES.md), with every theorem signature, diff, commit SHA, numeric example, constant, and citation verified directly against those sources on 2026-12-25. It should be reviewed by `@haoruilee` prior to creating an immutable GitHub release and submitting manually to MathDB.

---

## 10. Verified Bibliography

### Primary Formalization & Manuscript Sources
1. OpenAI, *The abc conjecture*, manuscript dated December 11, 2026 (82 pp.), [`openai/math` `preprints/The-abc-conjecture-December-11-2026/paper.pdf`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-abc-conjecture-December-11-2026/paper.pdf) (commit `0a7d702ba75db81ba09de7600adeefcd637588c1`, 2026-12-12).
2. OpenAI, `lean/docs/383.md` (*Diophantine problems*), at [`0a7d702ba75d`](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/docs/383.md) and [`d8a83e95f278`](https://github.com/openai/math/blob/d8a83e95f2784780115951f4e26343f0de305676/lean/docs/383.md).
3. OpenAI, `lean/ComparatorChallenges/ClassicalABC.lean` (blob `d8cb73a220546e9d30838755995eaf64360bcd83`), `ClassicalABC.json`, `EffectiveABC.lean`, `SharpHigherABC.lean`, and `OAI/NumberTheory/ABC/{Main,Basic,Scale,Obstruction,FiniteObstruction}.lean`, `OAI/NumberTheory/ABC/Rational/{Form,ProbesGrouping,ListBound,Assembly,Reduction,Deduction}.lean`, `OAI/NumberTheory/ABC/Assembly/Reduction.lean`, `OAI/NumberTheory/ABC/Cost/Main.lean`, `OAI/NumberTheory/ABC/Effective/{Statement,Main,EffectiveBound,OptimalSearch,OneTarget,Line/Nonvanishing}.lean` at `0a7d702ba75db81ba09de7600adeefcd637588c1`.
4. OpenAI, `README.md`, `CONTENTS.md`, `history.md`, `lean/formalization.yaml`, `lean/lake-manifest.json` at `0a7d702ba75db81ba09de7600adeefcd637588c1` (latest checked `main`: `25d68c071b4859f800ddbe07a3d51f37830104d2`, 2026-12-20).
5. The Formal Conjectures Authors, [`FormalConjectures/Wikipedia/ABC.lean`](https://github.com/google-deepmind/formal-conjectures/blob/dafc97c41c5b3807281840878d096534769e7876/FormalConjectures/Wikipedia/ABC.lean), commit `dafc97c41c5b3807281840878d096534769e7876` (unchanged on `main` `5f2098d5aa44`, 2026-12-23).

### Independent Verification & Parallel Proofs
6. Andrew Sutherland (MIT), *The abc conjecture: verification status*, updated 2026-12-15 14:23 UTC, [`https://math.mit.edu/~drew/abc/`](https://math.mit.edu/~drew/abc/) (with `logs/{axioms.log,scan.txt,env.txt,modules.txt,timeline.txt,ClassicalABC.judge.log,ClassicalABC.comparator-v4.34.0.log}`).
7. Andrew Sutherland (MIT), *Bridges to Formal Conjectures statements*, updated 2026-12-19 23:41 UTC, [`https://math.mit.edu/~drew/bridges/index.html`](https://math.mit.edu/~drew/bridges/index.html), [`ClassicalABCBridge.lean`](https://math.mit.edu/~drew/bridges/ClassicalABCBridge.lean), [`ClassicalABCBridge.log`](https://math.mit.edu/~drew/bridges/ClassicalABCBridge.log), [`CrossCheck.lean`](https://math.mit.edu/~drew/bridges/CrossCheck.lean).
8. Andrew Sutherland (MIT), *Verification of the Alpöge–Anonymous–Claude Lean proofs*, updated 2026-12-16 16:08 UTC, [`https://math.mit.edu/~drew/alpoge-anon-claude/`](https://math.mit.edu/~drew/alpoge-anon-claude/).
9. Luke Sernau, [`lsernau/abc-lean`](https://github.com/lsernau/abc-lean/tree/6b1a33c1a32933e35fb9584b09ac00f74f4eea16/), commit `6b1a33c1a32933e35fb9584b09ac00f74f4eea16` (2026-12-18), and Andrew Sutherland's verification page updated 2026-12-20 00:04 UTC, [`https://math.mit.edu/~drew/abc-lean/`](https://math.mit.edu/~drew/abc-lean/).

### Prize & Catalog Governance
10. The Justin Sun Prize, [`problems/catalog-0001-0100.md#JSP-000010`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/catalog-0001-0100.md#JSP-000010), [`problems/mathdb-pilot.json`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/mathdb-pilot.json), [`problems/mathdb-pilot.md`](https://github.com/TheJustinSunPrize/awards/blob/main/problems/mathdb-pilot.md), [`docs/award-process-mathdb.md`](https://github.com/TheJustinSunPrize/awards/blob/main/docs/award-process-mathdb.md), and closed issues/PRs `#2`, `#2058`, `#3025`, `#5026`, `#5145`, `#5511`.
11. MathDB problem page (blocked to automated fetch; HTTP `403`): [`https://mathdb.com/p/316096/abc-conjecture`](https://mathdb.com/p/316096/abc-conjecture).

### Classical Literature (as cited in OpenAI `paper.pdf` References)
12. D. W. Masser, Conjecture in "Open problems," *Proc. Symp. Analytic Number Theory* (W. W. L. Chen, ed.), Imperial College, London, 1985.
13. J. Oesterlé, *Nouvelles approches du « théorème » de Fermat*, Séminaire Bourbaki, Exp. 694, Astérisque 161–162 (1988), 165–186.
14. L. Szpiro, *Discriminant et conducteur des courbes elliptiques*, Astérisque 183 (1990), 7–18.
15. W. W. Stothers, *Polynomial identities and Hauptmoduln*, Quart. J. Math. Oxford Ser. (2) 32 (1981), 349–370; R. C. Mason, *Diophantine Equations over Function Fields*, LMS Lecture Note Series 96, Cambridge Univ. Press, 1984.
16. C. L. Stewart and R. Tijdeman, *On the Oesterlé–Masser conjecture*, Monatsh. Math. 102 (1986), 251–257; C. L. Stewart and K. Yu, *On the abc conjecture*, Math. Ann. 291 (1991), 225–230, and *II*, Duke Math. J. 108 (2001), 169–181.
17. N. D. Elkies, *ABC implies Mordell*, Int. Math. Res. Not. 1991 (1991), no. 7, 99–109.
18. P. Vojta, *Diophantine Approximations and Value Distribution Theory*, LNM 1239, Springer, 1987; *A more general abc conjecture*, Int. Math. Res. Not. 1998 (1998), no. 21, 1103–1116.
19. H. Pasten, *The largest prime factor of $n^2 + 1$ and improvements on subexponential ABC*, Invent. Math. 236 (2024), 373–385; *A bound related to the abc conjecture*, arXiv:2612.02284v1 (2026).
20. R. Zhang, *A subexponential upper bound for $\log c$ in the abc conjecture*, preprint, November 20, 2026.
21. S. Mochizuki, *Inter-universal Teichmüller theory, I–IV*, Publ. RIMS 57 (2021), 3–723; P. Scholze and J. Stix, *Why abc is still a conjecture*, report, 2018; S. Mochizuki, *Comments on the manuscript (2018-08 version) by Scholze–Stix*, September 2018.
22. E. Witt, *Zyklische Körper und Algebren der Charakteristik $p$ vom Grad $p^n$*, J. Reine Angew. Math. 176 (1937), 126–140.
23. D. Bryant and P. F. Tupper, *Diversities and the geometry of hypergraphs*, Discrete Math. Theor. Comput. Sci. 16 (2014), no. 2, 1–20.
24. OpenAI companion preprints cited in `paper.pdf`: *Adelic comparison for tensors and Hodge filtrations* (Dec 11, 2026); *Vojta's conjecture and strong Bombieri–Lang* (Dec 11, 2026); *Euclidean geometry in the asymptotic spectrum of tensors* (Nov 24, 2026).
