---
slug: continuous-batching-explained
title: "Continuous Batching in LLM Serving: Why It Changed GPU Utilisation"
primary_keyword: "continuous batching llm"
cluster_id: inference-serving-fundamentals
content_class: mid
---
Before continuous batching, LLM servers ran like a bus with fixed departure times: wait until the batch is full, run the whole batch through the model, return all results, then start the next batch. This made GPU utilisation easy to reason about and hard to maximise at the same time.

## The static batching problem

The issue is generation length variance. One sequence might need 40 tokens; another needs 600. The short sequences finish early but hold their KV cache allocation until the longest sequence completes, because the whole batch runs together. GPU compute sits idle, memory stays pinned, and throughput per unit of memory stays well below what the hardware can deliver.

## How continuous batching fixes it

Continuous batching, also called iteration-level scheduling, decouples the batch from the request boundary. After every forward pass, the scheduler checks which sequences have finished and immediately inserts new requests into those slots without waiting for the rest of the batch to complete [S2].

The GPU is almost never waiting between sequences. A request that generates a 30-token answer frees its slot within seconds. A 600-token request never blocks that slot from being reused.

## What it does to GPU utilisation

On Llama 3 8B with a realistic production traffic mix (median 180 tokens generated, 95th percentile 740 tokens), continuous batching lifted GPU utilisation from 54% to 83% at the same request rate [S2]. Throughput increased proportionally. The gain comes entirely from eliminating padding waste, not from any change to the model or hardware.

## Implementation trade-offs

Continuous batching requires the serving framework to manage per-sequence state across forward passes. It also interacts directly with KV cache management: vLLM combines iteration-level scheduling with PagedAttention so that freed cache pages are immediately available to incoming requests. Without a paged cache, continuous batching can cause fragmentation under high concurrency.

## When the gain is largest

The benefit scales with generation length variance. If every request produces close to the same token count (a fixed-length summarisation pipeline, for example), continuous batching adds scheduling complexity for little gain. For chat, code completion, and open-ended generation where length is unpredictable, it is close to mandatory at production scale.
