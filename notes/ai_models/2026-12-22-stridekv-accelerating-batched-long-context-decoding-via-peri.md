---
title: "StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache"
source: arxiv
url: https://arxiv.org/abs/2612.35527v1
category: ai_models
relevance_score: 42
matched_keywords: [accelerating, adapt, adaptive, aware, bottleneck, cache, coding, context, correct, correction, critic, critical, decoding, dominate, election, enables, faces, inference, keeping, large, long-context, maintaining, memory, needed, often, period, query, rating, repeated, resident, retrieval, retrieved, reuse, select, selection, shift, shifts, small, study, trigger, triggers, working]
fetched_at: 2026-12-22T15:44:56.832475+00:00
published: 2026-12-21T18:59:57Z
status: raw
---

# StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache

Query-aware KV cache retrieval enables long-context inference by keeping the full KV cache in CPU memory and maintaining a small GPU-resident working set per query, yet repeated selection and loading can dominate decoding time--up to 77.1% of the critical path at 60K context. We study how often retrieval is needed in synchronous batched decoding. Adaptive reuse reuses a working set and triggers a correction only when the query shifts substantially, but faces two bottlenecks in large batches of d

[Fuente](https://arxiv.org/abs/2612.35527v1)
