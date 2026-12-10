# MiniMax H3: memory residency before kernel tuning

**Evidence:** [public implementation and author measurements](https://github.com/Eljaja/vllm-omni-sparse-attention/tree/06b8a6142d7d68dc9ba3d5a44f92715330bd527c#readme). NVIDIA L40S, eight GPUs over PCIe, vLLM-Omni. Checkpoint weights were not modified.

## Bottleneck → intervention → observation

| Bottleneck | Intervention | Reported observation |
| --- | --- | --- |
| A timestep-only AdaLN projection stayed BF16 even under FP8 quantization and blocked TP1×U8 | Materialize its outputs in a timestep table and skip loading projection weights | GPU residency changed from >44 to 17.9 GiB/card in the reported topology comparison |
| Dense attention on the post-Ulysses shape was costly | Content-based block selection and a Triton sparse attention kernel | 2.655× kernel microbenchmark on S=37,760, H=7, D=128 at keep=0.26; not an end-to-end multiplier |
| Worker transferred a float32 video buffer | Convert to uint8 before the inter-process handoff | Handoff fell from 1.332 to 0.225 s; not total latency |

The reported end-to-end run went from **95.65 s to 21.9 s**. That is a combined change: precision/topology, attention, the output path **and denoising steps (16 → 10)**. It is not a same-step or equal-quality speedup. The reported 24/24 prompt-suite pass is a regression check, not formal quality equivalence.

## What did not ship

TeaCache was rejected in this setup: reusing the residual across scheduler steps was less attractive than taking fewer deliberate steps at a comparable runtime. Keep that finding workload-specific.

## Next comparison

Run baseline and optimized variants at **fixed 16 steps**, with identical checkpoints, resolutions, frame counts, prompts and seeds. Separate model stage, inter-process handoff, encode and wall time. Compare p50/p95, peak GPU memory and a predeclared quality check. Report 10-step latency as a separate operating point.
