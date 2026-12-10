# Experiment: when does routing on cache locality pay off?

**Status: proposed, not run.** [Nebius’s routing study](https://nebius.com/blog/posts/routing-is-the-difference-between-scaling-and-stalling#routing-strategies-compared) compares Kubernetes routing with a cache-aware policy that falls back when a replica is overloaded. It does not isolate a load-only baseline.

| Arm | Policy | Role |
| --- | --- | --- |
| A | Kubernetes ClusterIP | Deployment reference; document connection reuse |
| B | Least-loaded with overload guard | Load-only control |
| C | Cache match with the same load score, overload guard and fallback as B | Adds locality to B |

Use one pinned vLLM build and model, an identical GPU pool, arrival replay, output caps and seeds. Use synthetic agent-like histories with repeated prefixes and a mostly cold trace with matching length distributions. Start with the same cache state; distinguish deliberate prefix priming from startup warmup. Keep connection policy stable across arms; repeat and rotate run order.

Report p95 TTFT/TPOT, completed-request rate, cached/input tokens, errors, per-replica queue skew and **SLO-qualified output tok/s**. Run a low-load control and a sweep near saturation. The incremental locality comparison is **C vs B**, not C vs A. Publish the exact overload threshold and a sample sanitized trace before calling the result reproducible.

**Falsifier:** if C does not reliably improve qualified tok/s over B at the same error rate and tail latency, or gives back the warm gain on cold traffic, don't recommend it as the default policy.
