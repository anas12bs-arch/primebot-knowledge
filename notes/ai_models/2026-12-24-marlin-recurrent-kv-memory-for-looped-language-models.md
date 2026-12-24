---
title: "Marlin: Recurrent KV Memory for Looped Language Models"
source: arxiv
url: https://arxiv.org/abs/2612.39723v1
category: ai_models
relevance_score: 53
matched_keywords: [accuracy, block, blocks, bottleneck, chain, chain-of-thought, coding, current, dates, decoding, embed, embedding, failure, former, hidden, input, introduce, language, leakage, locks, looped, mechanism, media, memory, model, models, parameter, phase, place, project, projects, prompt, queries, rating, recurrent, reuse, separating, share, shared, state, states, though, thought, token, train, trained, transform, transformer, unseen, update, updates, value, without]
fetched_at: 2026-12-24T08:39:09.765955+00:00
published: 2026-12-23T18:46:32Z
status: raw
---

# Marlin: Recurrent KV Memory for Looped Language Models

Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden stat

[Fuente](https://arxiv.org/abs/2612.39723v1)
