# Measurement protocol

- **TTFT:** from actual client send to first visible output token. Record planned-arrival-to-send wait separately; report end-to-end queueing when relevant. Stream chunks are not necessarily tokens.
- **TPOT:** (last visible-token timestamp − first visible-token timestamp) / (visible output tokens − 1). Define the timing source. Exclude one-token requests from the two-SLO cohort and report them separately; don't silently turn missing timing into a pass.
- **Request goodput:** count of successful eligible completions meeting both TTFT and TPOT targets / measurement seconds.
- **Output-token goodput:** sum of visible output tokens from the same completions / measurement seconds. Ordinary output throughput counts successful output without those latency gates. vLLM's [request-level goodput settings](https://docs.vllm.ai/en/stable/cli/bench/serve/#-goodput) aren't a replacement for the token-weighted calculation.

Declare the request cohort at send time, warmup boundaries, percentile method, token accounting and denominator before running. For a finite replay, report the time from replay start to last terminal request event (including drain and timeouts); use the same policy for each arm. Track non-admitted, errored, timed-out, one-token and missing-timing requests separately. Never silently remove failures or include their output in goodput.

Record the model and engine revision, GPU topology, precision/KV format, batching and parallelism flags, arrival schedule, request/length distributions, seed, cache warmup, sample count and tolerances. Compare one variable at a time; when changes are coupled, label the combined result. Keep quality guardrails and raw sanitized artifacts separate from summaries.
