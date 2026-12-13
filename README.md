# Erdős Problem #373: Lean 4 proof

Unconditional Lean proof: the abc input is a theorem of openai/math (release of 12 Dec 2026), and the Lean build passes with standard axioms. Palomar entry [PALOMAR-2026-12-10-000029](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-10-000029) (markprizmic1-source/erdos373-abc-lean) proves the same statement with the abc conjecture as a hypothesis.

**Result.** `Challenge.lean` states, and `Solution.lean` proves, Erdős Problem 373 in its formal-conjectures form (`Erdos373.erdos_373`, commit 599cfdf): the equation n! = a₁! ⋯ aₖ! with n − 1 > a₁ ≥ ⋯ ≥ aₖ ≥ 2 has only finitely many solutions. Axioms: propext, Classical.choice, Quot.sound.

**Proof.** F. Luca proved that the abc conjecture implies the result (Math. Proc. Cambridge Philos. Soc. 143 (2007), 533–542). The averaging of radicals over consecutive pairs follows Luca, Saradha and Shorey. The list and finiteness helpers are adapted from synsis/CanonLeanBridge (`Bridge_Erdos373_MaxPrimeFac.lean`, Apache-2.0). `Derivations.lean` holds the derivation from the constant form of abc: a 2-adic count with Stirling's bound gives n − a₁ ≤ 4 (log a₁)², and abc on the consecutive pairs in (a₁, n], multiplied together, then bounds log a₁. The abc input is `OAI.NumberTheory.ABC.abc.variants.lt_constant_mul` from openai/math (https://github.com/openai/math, commit 0a7d702).

**OAI/.** The import closure of `OAI.NumberTheory.ABC.Main` (507 files), copied from `lean/` of openai/math at commit 0a7d702 with the changes listed in `OAI/PATCHES.md`, under its Apache-2.0 licence (`OAI/LICENSE`). `OAI/SHA256SUMS` lists the files.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. `OAI/PATCHES.md` lists the changes to the openai/math files for this toolchain.

**License.** Apache-2.0 (`LICENSE`). Definitions and statements copied from formal-conjectures (Google DeepMind) are under its Apache-2.0 licence.

Max Guillabert (CRX), 12 December 2026.
