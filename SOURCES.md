# Sources and Verification Log — JSP-000010 Exposition

All fetches performed on **2026-12-25 (UTC)**. No CAPTCHA or anti-bot gate was bypassed. No repository clones or Mathlib builds were downloaded.

## 1. Pinned Commit / Blob Identifiers

| Repository | Ref / Commit SHA | Commit Date (UTC) | Notes |
| --- | --- | --- | --- |
| `openai/math` | `0a7d702ba75db81ba09de7600adeefcd637588c1` | `2026-12-12T17:28:30Z` | PR #8: Dec 12 manuscripts and Lean formalizations (primary pinned ref) |
| `openai/math` | `d8a83e95f2784780115951f4e26343f0de305676` | `2026-12-15T07:46:08Z` | PR #9: Sutherland's verification target; `MinimalFourTermException.lean` updated; `OAI/NumberTheory/ABC/Witt/Shape.lean` added (outside `ClassicalABC` closure) |
| `openai/math` | `25d68c071b4859f800ddbe07a3d51f37830104d2` | `2026-12-20T01:19:35Z` | PR #10 (`main`): compare vs `d8a83e95f278` shows **0 files** matching `ABC`/`abc`/`383` |
| `openai/math` blob `lean/ComparatorChallenges/ClassicalABC.lean` | `d8cb73a220546e9d30838755995eaf64360bcd83` | — | Identical blob SHA across `0a7d702ba75d`, `d8a83e95f278`, and `25d68c071b48` |
| `google-deepmind/formal-conjectures` | `dafc97c41c5b3807281840878d096534769e7876` | — | Ref used by Andrew Sutherland's `bridges/index.html` and `CrossCheck.lean` |
| `google-deepmind/formal-conjectures` | `5f2098d5aa4410777edbbc2d49b5b8671eec7835` | `2026-12-23T21:23:27Z` | `main`: `FormalConjectures/Wikipedia/ABC.lean` byte-identical (`diff -u` empty) to `dafc97c4` |
| `lsernau/abc-lean` | `6b1a33c1a32933e35fb9584b09ac00f74f4eea16` | `2026-12-18T20:35:51Z` | "Initial release" — parallel rewriting of AAC proofs |

## 2. Fetched Primary Sources and HTTP Statuses

### `openai/math` (license confirmed via GitHub API: `Apache-2.0`)
| URL / Path | HTTP | Status / Observation |
| --- | :---: | --- |
| `api.github.com/repos/openai/math/git/trees/0a7d702ba75db81ba09de7600adeefcd637588c1?recursive=1` | 200 | `truncated: true`; worked around using `drew_abc_modules.txt` and Contents API |
| `raw/.../0a7d702b.../README.md`, `CONTENTS.md`, `history.md` | 200 | Confirmed AI authorship note, family 383 summary, and Dec 7 Alpöge N.B. |
| `raw/.../0a7d702b.../LICENSE` | 200 | Apache License 2.0 (also confirmed via repo metadata API) |
| `raw/.../0a7d702b.../lean/docs/383.md` & `d8a83e95.../lean/docs/383.md` | 200 | Diffed: only line numbers for later challenge files shifted; `ClassicalABC`, `EffectiveABC`, `SharpHigherABC` identical |
| `raw/.../0a7d702b.../lean/ComparatorChallenges/ClassicalABC.lean` | 200 | 69 lines; diffed against `FormalConjectures/Wikipedia/ABC.lean` |
| `raw/.../0a7d702b.../lean/ComparatorChallenges/ClassicalABC.json` | 200 | Confirmed `"enable_nanoda": false` and 3 permitted axioms |
| `raw/.../0a7d702b.../lean/ComparatorChallenges/EffectiveABC.lean` | 200 | 108 lines; 4-tower `cutoff δ` confirmed |
| `raw/.../0a7d702b.../lean/ComparatorChallenges/SharpHigherABC.lean` | 200 | 68 lines |
| `raw/.../d8a83e95.../lean/ComparatorChallenges/MinimalFourTermException.lean` | 200 | Updated challenge file verified |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Main.lean` | 200 | 109 lines; direct proof entry point |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Basic.lean` | 200 | `radical`, `Conjecture` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Scale.lean` | 200 | Master scale constants (`S ≥ 10^10`, `B = S^200`, `N`, `mstar`, `separation`) |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Obstruction.lean` | 200 | `Seed.Certified`, `Seed.GivesProbes`, `FiniteObstruction` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/FiniteObstruction.lean` | 200 | `Assembly.reduction Cost.no_transport` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Assembly/Reduction.lean` | 200 | `assembly` and `reduction` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Cost/Main.lean` | 200 (retry; initial 503) | `prices`, `price_jump`, `no_transport`; imports `ExtendedRiemannHypothesis.ColdPrice` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/Form.lean` | 200 | `Form`, `quota`, `quota'` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/ProbesGrouping.lean` | 200 | `group_powers`, `exists_factors` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/ListBound.lean` | 200 | `Param.InScale`, `scale`, `exclusions`, `length`, `Spaced`, `Forbidden` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/Assembly.lean` | 200 (retry; initial 503) | `assemble` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/Reduction.lean` | 200 | `forbidden`, `reduction` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Rational/Deduction.lean` | 200 | `of_forbidden` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/Statement.lean` | 200 | Constants, `EffectiveBound`, algorithm defs |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/Main.lean` | 200 | Six public theorems |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/EffectiveBound.lean` | 200 | `effective_abc_of_log_radical_bound` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/OneTarget.lean` | 200 (retry; initial 503) | `one_target` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/Line/Nonvanishing.lean` | 200 | `nonvanishing` |
| `raw/.../0a7d702b.../lean/OAI/NumberTheory/ABC/Effective/OptimalSearch.lean` | 200 | `optimal_search_of_log_radical_bound` |
| `raw/.../0a7d702b.../lean/formalization.yaml` | 200 | Lines 1260–1270 (`ClassicalABC`), 1420–1434 (`EffectiveABC`) |
| `raw/.../0a7d702b.../lean/lake-manifest.json` | 200 | `mathlib d13f23b723b8` (`leanprover-community/mathlib4.git`) |
| `raw/.../0a7d702b.../lean/lean-toolchain` | 503 | Transient Fastly/GitHub `Backend.max_conn reached`; Lean version `v4.34.1` (`5045d0056413266e57c625dcd7c365b10e377c52`) confirmed via Sutherland's `env.txt` |
| `raw/.../0a7d702b.../preprints/The-abc-conjecture-December-11-2026/README.md` | 200 | Confirms `build/main.tex` exists and gives citation block |
| `raw/.../0a7d702b.../preprints/The-abc-conjecture-December-11-2026/paper.pdf` | 200 | 1,020,947 bytes, 82 pages, extracted via `pdftotext` (6,834 lines) |
| `api.github.com/repos/openai/math/contents/lean/OAI/NumberTheory/ABC?ref=0a7d702b...` (typo'd ref in first call) | 404 | Typo in 40-char SHA; bypassed cleanly via `drew_abc_modules.txt` |

### `google-deepmind/formal-conjectures` (Apache-2.0 header confirmed in `ABC.lean`)
| URL / Path | HTTP | Status |
| --- | :---: | --- |
| `raw/.../dafc97c4.../FormalConjectures/Wikipedia/ABC.lean` | 200 | 86 lines; identical to `main` (`5f2098d5`) |

### Andrew Sutherland (MIT) Verification Pages
| URL | HTTP | Status / Observation |
| --- | :---: | --- |
| `https://math.mit.edu/~drew/` | 200 | Index confirms `abc/`, `abc-lean/`, `bridges/`, `beal/`, `flt/` |
| `https://math.mit.edu/~drew/abc/` | 200 | Last updated `2026-12-15 14:23 UTC`; all checks pass |
| `https://math.mit.edu/~drew/abc/logs/{axioms.log,scan.txt,env.txt,modules.txt,timeline.txt,ClassicalABC.judge.log,ClassicalABC.comparator-v4.34.0.log}` | 200 | Verified locally; 1,189 modules, 248,201 lines, 7 lexical `\badmit\b` matches, 0 `axiom`/`sorry`/`native_decide`/`unsafe` |
| `https://math.mit.edu/~drew/bridges/index.html` (also read from parent scratch cache) | 200 | Last updated `2026-12-19 23:41 UTC` |
| `https://math.mit.edu/~drew/bridges/{ClassicalABCBridge.lean,ClassicalABCBridge.log,CrossCheck.lean}` | 200 | 8 bridged theorems, all `[propext, Classical.choice, Quot.sound]` |
| `https://math.mit.edu/~drew/alpoge-anon-claude/` | 200 | Last updated `2026-12-16 16:08 UTC`; ABC projects pass |
| `https://math.mit.edu/~drew/abc-lean/` & `.../bridges/index.html` | 200 | Last updated `2026-12-20 00:04 UTC`; 287 theorems pass |

### `lsernau/abc-lean`
| URL | HTTP | Status |
| --- | :---: | --- |
| `raw/.../6b1a33c1.../README.md` | 200 | Confirms Anthropic PBC copyright, Apache-2.0, Claude authorship, and theorem overview |

### `TheJustinSunPrize/awards`
| URL / Path | HTTP | Status / Observation |
| --- | :---: | --- |
| `raw/.../main/mathdb-pilot.json` | 404 | Actual path is `problems/mathdb-pilot.json` |
| `raw/.../main/problems/mathdb-pilot.json` | 200 | `rollout.status: "prepared"`, `JSP-000010` mapped to MathDB `#316096` (`checked_at: "2026-10-12"`) |
| `raw/.../main/problems/mathdb-pilot.md` | 200 | `JSP-000010` row has empty Solver / Lean / Exposition columns |
| `raw/.../main/problems/catalog-0001-0100.md` | 200 | `JSP-000010` at lines 267–294 (`Current status: Open`, `Lean proof: No`) |
| `raw/.../main/docs/award-process-mathdb.md` | 200 | Confirmed official email `thejustinsunprize@hejustinsun.com` and domain `@hejustinsun.com` |
| `raw/.../main/{candidates,awards}/README.md` | 200 | No `JSP-000010` entries |
| `api.github.com/search/issues?q=repo:TheJustinSunPrize/awards+JSP-000010` | 200 | 6 closed issues/PRs: `#2`, `#2058`, `#3025`, `#5026`, `#5145`, `#5511` |
| `api.github.com/repos/TheJustinSunPrize/awards/issues/{2,2058,3025,5026,5145,5511}` + comments | 200 | Full `Federico2014` static reviews on `#5145` and `#5511` verified |

## 3. Blocked / Inaccessible URLs

| URL | HTTP | Reason / Mitigation |
| --- | :---: | --- |
| `https://mathdb.com/p/316096/abc-conjecture` | 403 | Anti-bot / Cloudflare gate on automated `curl`; not bypassed. Manual browser inspection required before submission. |
| `https://mathdb.com/about` | 403 | Same anti-bot gate; not bypassed. |

## 4. Notable Anomalies Resolved

- **Preprint directory listing vs. recursive tree:** GitHub's recursive tree API truncated `openai/math` (`truncated: true`), hiding `preprints/` and `lean/OAI/NumberTheory/ABC/`. Direct raw/API URLs confirmed `preprints/The-abc-conjecture-December-11-2026/paper.pdf` (HTTP `200`, 82 pages) and `build/main.tex` (referenced by preprint `README.md`, not downloaded separately).
- **Email domain check:** Confirmed verbatim from `docs/award-process-mathdb.md` lines 163 and 229 that the official prize-team address is **`thejustinsunprize@hejustinsun.com`** (domain `@hejustinsun.com`, not `@hejustinsunprize.com`).
- **Paper vs. Lean cutoff constant:** Manuscript Theorem A cites `tow_6(10^15 * N)`, while `EffectiveABC.lean` formalizes a 4-tower `cutoff δ` (`3 ^ 2 ^ (2 ^ ((2 ^ ⌈64000/η⌉₊) ^ 50)) ^ 3` with `η = δ / (1 + 2δ)`). Both are documented accurately side-by-side in `EXPOSITION.md`.
- **Two `abc` proof routes:** `openai/math` family 383 proves classical `abc` both directly (`OAI.NumberTheory.ABC.Main`, non-effective) and via the three-marked line (`OAI.NumberTheory.ABC.Effective.Main`, effective).
- **Local Lean build not executed:** Kept disk light as instructed; verification figures cite Andrew Sutherland's published logs at `https://math.mit.edu/~drew/abc/`.
