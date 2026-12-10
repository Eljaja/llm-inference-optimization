# vLLM / AIBrix: diagnose the saturation point

**Evidence:** sanitized summary of hands-on work with vLLM/AIBrix on Kubernetes and NVIDIA L40S. No raw production traces or performance results in this case.

## The problem

Configured RPS is not necessarily delivered to the gateway. A client concurrency cap can suppress the offered load when latency climbs. A benchmark with repeated prefixes can also hide prefill pressure that appears under colder traffic. Neither apparent throughput nor a prefix hit rate identifies the bottleneck by itself.

## How to isolate it

1. Record scheduled arrivals, actual client sends, gateway admissions and successful completions separately.
2. Record client wait, engine enqueue-to-schedule delay, remaining time to first token, and decode time. Use durations within the same clock domain; propagate request IDs.
3. Sweep arrival rate with the same model, sampled lengths, output caps and replica count. Run repeated-prefix and cold-prefix traces separately. Fix the route policy or make it the only variable.
4. Inspect per-replica queue depth, cached/input tokens, errors and output-token goodput under the same TTFT/TPOT targets.

**Decision:** locate the first stage where work backs up before tuning batching, cache locality or replica count. Treat a result from a closed-loop concurrency-limited client as such, not as evidence of capacity at the nominal open-loop rate.

[Measurement protocol](../methodology.md) · [Follow-up routing experiment](../experiments/cache-aware-routing.md)
