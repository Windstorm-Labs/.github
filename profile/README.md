# Windstorm Labs

**Experimental code and reproducibility infrastructure for the Windstorm Institute paper series.**



---

## Series Index

| # | Repository | Status | DOI | Compute |
|---|------------|--------|-----|---------|
| 1 | [fons-constraint](https://github.com/Windstorm-Labs/fons-constraint) | ✅ Published | [10.5281/zenodo.19274048](https://doi.org/10.5281/zenodo.19274048) | — |
| 2 | [receiver-limited-floor](https://github.com/Windstorm-Labs/receiver-limited-floor) | ✅ Published | [10.5281/zenodo.19322973](https://doi.org/10.5281/zenodo.19322973) | ~8 hrs Nvidia GPU |
| 3 | [throughput-basin](https://github.com/Windstorm-Labs/throughput-basin) | ✅ Published | [10.5281/zenodo.19323194](https://doi.org/10.5281/zenodo.19323194) | Meta-analysis |
| 4 | [serial-decoding-basin](https://github.com/Windstorm-Labs/serial-decoding-basin) | ✅ Published | [10.5281/zenodo.19323423](https://doi.org/10.5281/zenodo.19323423) | — |
| 5 | [dissipative-decoder](https://github.com/Windstorm-Labs/dissipative-decoder) | ✅ Published | [10.5281/zenodo.19433048](https://doi.org/10.5281/zenodo.19433048) | ~6 hrs Nvidia GPU |
| 6 | [inherited-constraint](https://github.com/Windstorm-Labs/inherited-constraint) | ✅ Published | [10.5281/zenodo.19432911](https://doi.org/10.5281/zenodo.19432911) | ~4 hrs Nvidia GPU |
| 7 | [throughput-basin-origin](https://github.com/Windstorm-Labs/throughput-basin-origin) | ✅ Published | [10.5281/zenodo.19498582](https://doi.org/10.5281/zenodo.19498582) | ~14.5 hrs Nvidia GPU |
| 8 | [vision-basin](https://github.com/Windstorm-Labs/vision-basin) | ✅ Published | [10.5281/zenodo.19672827](https://doi.org/10.5281/zenodo.19672827) | ~30 hrs Nvidia GPU |
| 9 | [hardware-basin](https://github.com/Windstorm-Labs/hardware-basin) | ✅ Published | [10.5281/zenodo.19672921](https://doi.org/10.5281/zenodo.19672921) | ~10 hrs Nvidia GPU |

**Paper 7 canonical repository:** [Windstorm-Institute/throughput-basin-origin](https://github.com/Windstorm-Institute/throughput-basin-origin). The Labs mirror tracks the experiment protocols; the canonical repo holds the formal manuscript, the internal adversarial review, complete CSVs, plots, and the [Paper 7.1 tracking issue](https://github.com/Windstorm-Institute/throughput-basin-origin/issues/1).

> **Read this before citing Paper 7.** The paper is published together with its full internal adversarial review, which identifies four blocking items that constrain the headline. The defensible claim is *"At 92M parameters, on Markov synthetic data with corpus-specific BPE tokenizers, training-data token entropy is the dominant predictor of achieved BPT, and we find no positive evidence of a transformer-specific ~4-bit ceiling in this regime."* The stronger claim requires the Paper 7.1 re-runs.

---

## Track 2 — Entropic Bounds in Analog Systems · 7 papers (Papers 10–16 globally)

The same Clausius-inequality lens applied to gravity-adjacent physical systems. Code mirrors for the Track 2 papers live here; the analyses span QuTiP Lindblad simulations, SPARC and Genzel reanalyses, dimensional-analysis case studies, and lattice quantum field theory.

| # | Repository | Status | DOI | Compute |
|---|------------|--------|-----|---------|
| 10 | [phonon-extraction-bound](https://github.com/Windstorm-Labs/phonon-extraction-bound) | ✅ Paper published · scripts pending | [10.5281/zenodo.20014391](https://doi.org/10.5281/zenodo.20014391) | QuTiP Lindblad — CPU |
| 11 | [gravitational-entropy-escrow](https://github.com/Windstorm-Labs/gravitational-entropy-escrow) | ✅ Published | [10.5281/zenodo.20032023](https://doi.org/10.5281/zenodo.20032023) | SPARC + Genzel reanalyses — CPU |
| 12 | [c8-clarification-note](https://github.com/Windstorm-Labs/c8-clarification-note) | ✅ Published | [10.5281/zenodo.20041992](https://doi.org/10.5281/zenodo.20041992) | sympy + numerical — CPU (<1s) |
| 13 | [lattice-qft-test](https://github.com/Windstorm-Labs/lattice-qft-test) | ✅ Published | [10.5281/zenodo.20057538](https://doi.org/10.5281/zenodo.20057538) | numpy + scipy.linalg.eigh — CPU (~10 min for 1+1D scan); 3+1D companion uses Nvidia GPU |
| 14 | [escrow-spacetime](https://github.com/Windstorm-Labs/escrow-spacetime) | ✅ Published | [10.5281/zenodo.20126091](https://doi.org/10.5281/zenodo.20126091) | numpy + scipy.linalg — CPU; cross-references the lattice runs from Paper 13 (translation paper has no new compute beyond Paper 11's framework) |
| 15 | [nesc-recipe](https://github.com/Windstorm-Labs/nesc-recipe) | ✅ Published | [10.5281/zenodo.20145106](https://doi.org/10.5281/zenodo.20145106) | numpy + scipy.linalg — CPU; 1+1D scalar field lattice at N ∈ [200, 1200]; Paper 13 ΔK modular-Hamiltonian scripts (boost-generator moment-concentration context) — do not reproduce Paper 15 Tables 1–4 |
| 16 | [compton-corollary](https://github.com/Windstorm-Labs/compton-corollary) | ✅ Published | [10.5281/zenodo.20163451](https://doi.org/10.5281/zenodo.20163451) | python stdlib (math.exp, math.log2) — CPU (<1s); reproduces §3 ratios table |
---

## Quick Links

- **Paper publications:** [Windstorm-Institute](https://github.com/Windstorm-Institute)
- **Institute website:** [windstorminstitute.org](https://windstorminstitute.org)
- **Principal Investigator:** Grant Lavell Whitmer III

## Reproducibility

All experiments designed for:
- **Hardware:** Current-generation Nvidia GPU (32 GB VRAM, CUDA)
- **OS:** Ubuntu 24.04
- **Python:** 3.11+

See individual repository READMEs for quick-start instructions, exact dependency versions, runtime estimates, and validation steps. Compute figures above are the original experiment costs; for papers whose runnable scripts live in the canonical [Windstorm-Institute](https://github.com/Windstorm-Institute) repo or the Zenodo deposit, each repo's README states exactly what it currently contains.

## Contributing

- Found an issue? Open a ticket on the relevant repository.
- Want to extend? Fork and submit a PR.
- Questions? Contact via the institute website.

---

*Code: MIT License · Data: CC BY 4.0*
