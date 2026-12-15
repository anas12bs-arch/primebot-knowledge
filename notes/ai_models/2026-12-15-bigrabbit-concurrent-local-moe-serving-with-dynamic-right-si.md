---
title: "BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching"
source: arxiv
url: https://arxiv.org/abs/2612.22935v1
category: ai_models
relevance_score: 46
matched_keywords: [agent, agents, because, cache, cause, center, compete, consumer, context, continuous, current, decode, dynamic, easing, engine, engines, enter, execution, exist, existing, expert, experts, hosted, increasing, local, loses, memory, mixture-of-experts, model, models, parallel, peaks, request, right, self-hosted, serve, serving, shrink, shrinks, state, style, through, users, weigh, weight, weights]
fetched_at: 2026-12-15T13:27:22.948725+00:00
published: 2026-12-14T18:57:31Z
status: raw
---

# BigRabbit: Concurrent Local MoE Serving with Dynamic Right-Sized Batching

Self-hosted mixture-of-experts (MoE) models on consumer GPUs increasingly serve concurrent users and parallel agents. Because their weights exceed GPU memory, local engines keep only an expert cache on the GPU, where it competes with request state for memory. Decode throughput therefore peaks at an interior batch size that shrinks as contexts grow, and existing engines miss it: serial execution forfeits up to 6.35x decode throughput, and datacenter-style continuous batching loses up to 1.86x. We

[Fuente](https://arxiv.org/abs/2612.22935v1)
