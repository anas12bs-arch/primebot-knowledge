---
title: "Not Every Loop Needs Every Bit: Adaptive Low-Bit Reuse for Looped Language Models"
source: arxiv
url: https://arxiv.org/abs/2612.48228v1
category: ai_models
relevance_score: 43
matched_keywords: [accuracy, across, adapt, adaptive, allow, block, choosing, correct, correction, count, cross, earlier, every, fixed, generate, keeping, language, later, layer, looped, loops, lowest, model, models, needs, number, often, output, reading, repeated, reuse, share, shared, store, study, token, trade, trade-off, weigh, weight, weights, while, without]
fetched_at: 2026-12-31T03:33:50.985316+00:00
published: 2026-12-30T11:05:55Z
status: raw
---

# Not Every Loop Needs Every Bit: Adaptive Low-Bit Reuse for Looped Language Models

Looped language models store a shared block of weights once but read it repeatedly to generate each token. We study the trade-off between accuracy and the number of weight bits read per token while keeping the stored weights and loop count fixed. We find that the lowest bits of shared weights often make similar corrections to a layer's output across consecutive loops, allowing later loops to reuse an earlier correction without rereading those bits. By choosing when to read the lowest bits and wh

[Fuente](https://arxiv.org/abs/2612.48228v1)
