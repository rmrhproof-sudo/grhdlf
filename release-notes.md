# Release notes

## v4

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions and Abelian Number Fields**

Robert Martinez (REM2) · Preprint · 738 pages

Paper dated December 19, 2026 · Released December 22, 2026 (EST)

[View PDF](GRH_v4.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4.pdf) · [View LaTeX source](GRH_v4.tex) · [Download LaTeX source](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v4)

[Complete v4 package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/release-v4.zip) · [Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4_Lean.zip) · [Lean alignment table](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/LEAN-ALIGNMENT.tsv) · [AUX file](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4.aux) · [Dependency graph](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/GRH_v4_DAG.tsv) · [Release checksums](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v4/SHA256SUMS)

The paper presents a complete proof in prose of the Riemann hypothesis and of the generalized Riemann hypothesis for all Dirichlet L-functions.

Part I shows by classical means that the Riemann hypothesis is equivalent to an inequality for a smoothed prime-power sum at the fourth powers of integers. An oscillation argument for Mellin transforms then shows that a one-sided bound for quadratically twisted sums in arithmetic progressions implies the generalized Riemann hypothesis for every Dirichlet character.

Part II proves the twisted bound. A nonzero lattice vector built from a chain of theta lifts is divisible by many prime powers. Comparing its length with a height bound controls the twisted sum. The argument follows the Lean code released by Levent Alpöge (20 November 2026) and by Luke Sernau et al. (25 November 2026), all at Anthropic, in collaboration with Claude. The mathematical inputs come from the published literature. The paper also cites the original announcement and Lean releases for attribution.

Section 7.3 proves the Riemann hypothesis for the Dedekind zeta function of every abelian number field, including all quadratic and cyclotomic fields and their subfields, and for its twists by Dirichlet characters composed with the norm.

In version 4, the alignment table covers all 1,011 numbered results. The companion Lean package proves a formal statement corresponding to each of the 955 results in the argument leading to GRH.

The Lean declaration for Theorem 6.2 uses the upstream GRH theorem. The separately checked Part I proof does not use that theorem.

SHA-256 of `GRH_v4.pdf`: `86318b757b38050f22fb43ea30d45b7ba2af560edfd4b5ca5749c52c9bcb5389`

SHA-256 of `GRH_v4.tex`: `09b418913cb6fe19f34e40f02cdbe16a3974f9e20f74dcdc9dd15e138f214268`

## v3c

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions and Abelian Number Fields**

Robert Martinez (REM2) · Preprint · 730 pages

Paper dated December 8, 2026 · Released December 8, 2026 (EST)

[View PDF](GRH_v3c.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/GRH_v3c.pdf) · [View LaTeX source](GRH_v3c.tex) · [Download LaTeX source](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/GRH_v3c.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v3c)

[Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/GRH_v3c_Lean.zip) · [Lean alignment table](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/LEAN-ALIGNMENT.tsv) · [AUX file](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/GRH_v3c.aux) · [Dependency graph](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/GRH_v3c_DAG.tsv) · [Release checksums](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3c/SHA256SUMS)

Theorems 7.9 and 7.11 give the critical-line conclusion Re(s) = 1/2 for zeros in the open critical strip. The alignment table covers all 1,011 numbered results, including the 960 on the path to GRH.

SHA-256 of `GRH_v3c.pdf`: `c3529e508ea86c5c22f6af55a03f89a2528f439a28aa6e53016d07de18e123c2`

SHA-256 of `GRH_v3c.tex`: `172cfa499ed80ce1d9fb09266418a58acb8c028bcd6e7727e534f135188632a6`

## v3b

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions and Abelian Number Fields**

Robert Martinez (REM2) · Preprint · 730 pages

Paper dated December 6, 2026 · Released December 6, 2026 (EST)

[View PDF](GRH_v3b.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/GRH_v3b.pdf) · [View LaTeX source](GRH_v3b.tex) · [Download LaTeX source](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/GRH_v3b.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v3b)

[Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/GRH_v3b_Lean.zip) · [Lean alignment table](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/LEAN-ALIGNMENT.tsv) · [AUX file](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/GRH_v3b.aux) · [Dependency graph](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/GRH_v3b_DAG.tsv) · [Release checksums](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3b/SHA256SUMS)

Theorems 7.9 and 7.11 treat Dedekind zeta functions of abelian number fields and their Dirichlet norm twists. Every zero in the open critical strip satisfies Re(s) = 1/2. The alignment table links numbered results to Lean declarations, including Theorem 6.2.

SHA-256 of `GRH_v3b.pdf`: `00958c15586d9bf167a6b8d90c59f50af300dde657638ee2779a0831740a2771`

SHA-256 of `GRH_v3b.tex`: `66c0964a1f57ee5539339f0f1443d39cbea6cc5014c45d616778b5638c263142`

## v3

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions and Abelian Number Fields**

Robert Martinez (REM2) · Preprint · 720 pages

Paper dated December 1, 2026 · Released December 1, 2026 (EST)

[View PDF](GRH_v3.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3/GRH_v3.pdf) · [View LaTeX source](GRH_v3.tex) · [Download LaTeX source](https://raw.githubusercontent.com/rmrhproof-sudo/grhdlf/main/GRH_v3.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v3)

[Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3/GRH_v3_Lean.zip) · [Lean alignment table](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3/LEAN-ALIGNMENT.tsv) · [Release checksums](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v3/SHA256SUMS)

Section 7.3 extends the argument of v2 to the Dedekind zeta functions of abelian number fields and their Dirichlet norm twists. Every zero in the open critical strip satisfies Re(s) = 1/2.

SHA-256 of `GRH_v3.pdf`: `93fb9e613b5e7c76a1d600b2e3ccf76859707ca165a3eb317358eac92c729d0b`

SHA-256 of `GRH_v3.tex`: `dff43d61101e4e06f65e75e2531022c62191d408c66378a28afa89e40f4fd02d`

## v2

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions**

Robert Martinez (REM2) · Preprint · 719 pages

Paper dated November 28, 2026 · Released November 30, 2026 (EST)

[View PDF](GRHDLF_v2.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v2/GRHDLF_v2.pdf) · [View LaTeX source](GRHDLF_v2.tex) · [Download LaTeX source](https://raw.githubusercontent.com/rmrhproof-sudo/grhdlf/main/GRHDLF_v2.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v2)

[Lean package](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v2/GRHDLF_v2_Lean.zip) · [Lean alignment table](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v2/LEAN-ALIGNMENT.tsv) · [Release checksums](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v2/SHA256SUMS)

This edition expands the proof of the twisted bound in Part II. The companion package brings together Part I and the Lean restatements. The alignment table covers the 963 results in the argument leading to GRH.

SHA-256 of `GRHDLF_v2.pdf`: `0ee9d5088d6c7eba5934bf01d7fbe1c15b7b2c33cf5e4928a2a36fe3d0154ff6`

SHA-256 of `GRHDLF_v2.tex`: `551e58c2e92e505dff4c193261cb0676d5cc88ef4165159b5de8723e175a9f63`

## v1

**On the Generalized Riemann Hypothesis for Dirichlet L-Functions**

Robert Martinez (REM2) · Preprint · 655 pages

Paper dated November 26, 2026 · Released November 26, 2026 (EST)

[View PDF](GRHDLF.pdf) · [Download PDF](https://github.com/rmrhproof-sudo/grhdlf/releases/download/v1/GRHDLF.pdf) · [View LaTeX source](GRHDLF.tex) · [Download LaTeX source](https://raw.githubusercontent.com/rmrhproof-sudo/grhdlf/main/GRHDLF.tex) · [GitHub release](https://github.com/rmrhproof-sudo/grhdlf/releases/tag/v1)

Part I develops the fourth-power criterion for RH and the twisted criterion for Dirichlet GRH. Part II proves the twisted bound by comparing the divisibility and length of a lattice vector constructed by theta lifts. The argument follows the Lean work of Levent Alpöge and Luke Sernau et al. at Anthropic.

SHA-256 of `GRHDLF.pdf`: `2c2085de9f9a2446df426d44893fdc045e7c457135f506a2f23183197fd6bbed`

SHA-256 of `GRHDLF.tex`: `28c4a52e9fc1266e52cf6876d140e2b8cf15622734b141fc7f4dc8adf3acdd59`
