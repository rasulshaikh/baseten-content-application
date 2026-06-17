---
slug: kv-cache-memory-optimization
title: "KV Cache Memory Optimisation: What Teams Get Wrong at Scale"
primary_keyword: "kv cache memory optimisation llm"
cluster_id: inference-serving-fundamentals
content_class: mid
---
The KV cache is the largest single consumer of GPU memory in a running LLM server. At Llama 3 70B in FP16 with an 8k context window, the KV cache for one sequence at full context occupies roughly 20 GB of HBM. How you manage that allocation determines your throughput ceiling far more than GPU count does.

## What the KV cache is

During each forward pass, the attention mechanism computes key and value tensors for every token in the context. Recomputing these on every subsequent generation step is prohibitively expensive, so they are cached and grown incrementally. The cache scales linearly with sequence length and with the product of attention heads and head dimension. Longer contexts eat memory faster.

## Pre-allocation vs paged allocation

The naive approach pre-allocates a fixed block per sequence at the maximum supported context length. A 256-token request and an 8k-token request get the same block. GPU memory fills quickly, concurrency craters, and most of the allocation is wasted on sequences that never approach the maximum length.

PagedAttention treats KV cache like OS virtual memory. Blocks are allocated in fixed pages (16 or 32 tokens per page is typical) and assigned on demand [S3]. A short request uses a handful of pages; a long one uses more. Effective concurrency scales with actual usage, not worst-case usage, which typically means 2-3x more concurrent sequences on the same hardware.

## KV cache quantisation

FP16 is the standard KV cache precision. Quantising to INT8 halves the memory footprint at a quality cost that is often below measurement error for tasks like summarisation and code completion, but measurable on long-context retrieval tasks [S3]. FP8 is increasingly supported and sits between the two on both memory savings and quality impact. Validate against your own eval set before committing to a quantisation level in production.

## The practical checklist

Set max model length to your actual 95th-percentile context length, not the model maximum. Enable INT8 KV cache unless your benchmarks show degradation on your specific workload. Monitor cache eviction rate under production traffic - evictions signal that memory, not compute, is your binding constraint. Add HBM utilisation as a first-class metric alongside TTFT and throughput in your serving dashboards.
