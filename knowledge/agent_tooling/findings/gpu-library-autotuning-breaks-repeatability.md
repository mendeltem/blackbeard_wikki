---
id: gpu-library-autotuning-breaks-repeatability
typ: befund
status: gemessen
thema: knowledge/agent_tooling
stand: 2026-12-27
herkunft: own runs on an RTX A5000, 2026-12-26 and 2026-12-27, public test data
verweist_auf: []
---

# A GPU library that times its kernels at every start breaks repeatability, although all seeds and deterministic switches are set

## Aussage

A photo-to-3D pipeline (ReconViaGen v0.2 on top of TRELLIS) gave three different models in ten equal runs (groups of 7, 2 and 1), with fixed seeds, `torch.use_deterministic_algorithms(True, warn_only=True)`, `CUBLAS_WORKSPACE_CONFIG=:4096:8` and `SPCONV_ALGO=native`. The day before, three runs had been equal and "exactly equal" had been reported.

The cause was spconv 2.3.6. At every program start its matrix tuner (`tune_and_cache` in `spconv/algo.py`) times 10 to 18 ways of multiplying (kernel types and tile sizes) and keeps the fastest one per case. The ways round differently, and which one wins depends on timing noise. `SPCONV_ALGO=native`, the switch recommended in the TRELLIS and ReconViaGen apps against the start benchmark, does not stop it: spconv itself never reads that variable, the calling code uses it to choose the convolution algorithm, and the matrix tuner below stays active. PyTorch cannot warn, because the choice happens inside the foreign library. Inside one process the choice is kept, so repeating in one process shows nothing.

Fixing one way for all cases gave equal output in all 5,988 network layers over 10 separate starts, and the whole chain (shape, fitting, texture) was equal in 10 of 10 separate runs, largest difference 0.

## Trägt

- Found with an md5 fingerprint of every layer output over 14 separate starts: the first layer that differed was a sparse convolution every time.
- Full-chain test after the fix, 10 separate starts, one figure with 3 photos: point positions, fitted shape and colours identical.

## Trägt nicht

- Only one GPU model and one driver were tested. Equality between different cards is not claimed.
- The full chain was repeated for one object only.
- What the fixed way costs in speed was not measured separately.

## Bruchindikator

Ten separate starts with the fixed way that differ in any layer, or a spconv version that keeps its tuning result on disk.

## Ablesung

1. Test repeatability with separate program starts, never inside one process. Three runs are too few: with groups of 7, 2 and 1, three runs look equal often.
2. If equal seeds give different output, fingerprint every layer and read the first one that differs.
3. With foreign GPU libraries look for automatic tuning by time ("tune", "benchmark", "auto") and pin one choice. For spconv 2.3.6: replace `spconv.pytorch.ops.GEMM_CPP` by a `GemmTunerSimple` that knows only one way per number format, before the network is loaded.
4. A switch that is named against the problem is not a proof that the problem is gone. Measure after setting it.

## Quellen

- spconv, software, version 2.3.6: https://github.com/traveller59/spconv
- Chang et al. 2025, ReconViaGen, arXiv: https://arxiv.org/abs/2510.23306 ; code: https://github.com/GAP-LAB-CUHK-SZ/ReconViaGen
- Xiang et al. 2024, TRELLIS, arXiv: https://arxiv.org/abs/2412.01506
- PyTorch, notes on reproducibility: https://docs.pytorch.org/docs/stable/notes/randomness.html
- Own runs 2026-12-26 and 2026-12-27.
