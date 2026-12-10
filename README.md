# LLM Inference Optimization

Engineering case studies by Ilya Fedotov. What changed, what was measured, and what the results do **not** establish.

| Case | What it shows | Evidence |
| --- | --- | --- |
| [MiniMax H3 on 8× L40S](cases/minimax-h3-l40s.md) | Remove a timestep-only BF16 projection from GPU residency; profile sparse attention and the video output path | Public implementation and author-reported measurements |
| [vLLM/AIBrix saturation and KV reuse](cases/vllm-aibrix-serving.md) | Tell client-side throttling, engine queues and cache effects apart | Sanitized production experience; no private traces or figures |
| [Cache locality vs. load balancing](experiments/cache-aware-routing.md) | Isolate the incremental value of cache awareness under both warm and cold traffic | Proposed experiment; not run |

[Measurement protocol](methodology.md) · [Case template](case-template.md)

Start with H3 for a concrete optimization, then read the serving case for why aggregate tokens/s alone is not a useful deployment target.

Public references stay linked to their original repositories. No customer data, private code, deployment configuration or unapproved production numbers are included. Measured case-study figures are not independent replications.
