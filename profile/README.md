# Demonstrandum

**Demonstrandum is a verification-first, multi-agent AI mathematics pipeline,
directed and audited by John Erlbacher (Independent Researcher).** Its house
rule is that no claim is ever accepted on an AI's word: the unit of progress is
an artifact on disk plus an independently written checker that accepts it, so
every result is mechanically checkable by a reader with zero trust in any AI or
in the author. Wave 1 delivered 13 verified results — 11 refutations of
published conjectures, one proof of a published conjecture, and one numerical
record — each frozen verbatim from its source before attack and backed by a
runnable certificate or a Lean 4 proof accepted by the kernel.

## Headline results (wave 1)

Grades: **kernel** = the whole claim is a Lean 4 theorem accepted by the kernel
under only the three standard mathlib axioms; **dual-checker** = certificate
accepted by ≥ 2 independently written checkers plus mutation testing;
**audit-panel** = banked runnable checker plus adversarial clean-room audits
across model families.

- **Discrete Borsuk cube-characterization conjecture disproved** (Conjecture 3,
  arXiv:2508.20009) — a four-point counterexample, formally verified in Lean 4.
  *(kernel)*
- **C(13) ≥ 36 for the "no 5 on a sphere" grid problem** — an explicit
  36-point construction, improving the strongest published lower bound
  (AlphaEvolve's C(12) ≥ 33). *(dual-checker)*
- **Sun's Conjecture 4.6 refuted** (arXiv:2108.07723) — fails at the prime
  p = 29, the first beyond Sun's published table, certified by four independent
  exact-arithmetic programs. *(dual-checker)*
- **Elizalde–Luo nonnesting-permutation conjecture proved** (DMTCS 27:1) —
  count = 3ⁿ − 3·2ⁿ⁻¹ + 1, with two independent proofs and exhaustive
  machine checks. *(audit-panel)*
- **Graffiti Conjectures 143 and 154 refuted** — exact rational counterexamples
  on dumbbell and lollipop graphs, each verified by two independent routes.
  *(dual-checker)*
- **Solubilizer Conjectures A.1, A.13, A.16 refuted** (arXiv:2412.16177) — group
  -theoretic counterexamples with independent checkers and cross-model audits.
  *(dual-checker / audit-panel)*
- **Plus four more refutations** — IRIS 6.1, TxGraffiti/Davila 9, a Pandey
  parity conjecture (both directions), and Koch–Narayan 1. *(dual-checker)*

Full catalog with exact statements, per-result "what this does NOT show"
caveats, and one-command verification: the **[artifacts
repository](https://github.com/demonstrandum-research/artifacts)**.

## Links

- **Artifacts + verification battery:** https://github.com/demonstrandum-research/artifacts
- **Archived, citable snapshot (DOI):** https://doi.org/10.5281/zenodo.20673865
- **Author ORCID:** https://orcid.org/0009-0003-6851-4139
- **Contact:** John Erlbacher — erlbacher.research@gmail.com

## Methods

Results are produced by a multi-agent workflow built on Claude language models
(Anthropic) with adversarial cross-checks by a different model family (OpenAI
Codex/GPT); a human directs the campaigns, audits every gate, and takes full
responsibility for the claims. Nothing is accepted on a model's word — every
accepted result carries a machine-verifiable artifact.
