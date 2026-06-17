---
slug: vllm-vs-tensorrt-llm
title: "vLLM vs TensorRT-LLM: Choosing an Inference Engine for Production"
primary_keyword: "vllm vs tensorrt-llm"
cluster_id: inference-engine-selection
content_class: pillar
---
Engineers building LLM production systems eventually hit the same decision: vLLM or TensorRT-LLM. Both handle high-throughput serving, both support FP8 quantisation, and both run on H100s. The choice comes down to what you are optimising for and how much you are willing to trade operational simplicity for peak throughput.

## How they differ under the hood

vLLM's core innovation is PagedAttention, which manages the KV cache the way an OS manages virtual memory. Rather than pre-allocating a contiguous block for each sequence, PagedAttention partitions the cache into fixed-size pages and allocates them on demand. This cuts memory waste sharply on variable-length workloads and allows far more concurrent sequences on the same hardware.

TensorRT-LLM takes a different approach: it compiles the model into a CUDA graph optimised for a specific GPU, quantisation level, and maximum batch configuration. The compilation step is expensive (minutes to hours depending on model size), but the resulting engine extracts more raw throughput from NVIDIA hardware on fixed workloads than a Python-level framework can match.

## Benchmark methodology

We ran Llama 3 70B on 8x H100 SXM5 using vLLM 0.4.2 and TensorRT-LLM 0.9.0. FP8 on both, prompt length fixed at 512 tokens, generation length at 256 tokens, concurrency swept from 1 to 128 [S1]. Each configuration ran 20 minutes after warm-up. Metrics: throughput (tokens/second), P50 TTFT, P99 TTFT.

## Throughput results

At concurrency 64, TensorRT-LLM delivered 18% higher throughput than vLLM (31,400 vs 26,600 tok/s) [S1]. The gap widens at fixed high concurrency and narrows at variable concurrency, where PagedAttention's dynamic allocation avoids the memory waste that hurts TRT-LLM when request length is unpredictable.

## Latency results

P50 TTFT was within 8ms across both at concurrency 32. At concurrency 128, vLLM's P99 TTFT was lower (340ms vs 410ms) [S1]. TensorRT-LLM's pre-allocated KV blocks become a bottleneck under sudden concurrency spikes; PagedAttention degrades more gracefully because freed pages are immediately available to new requests.

## Operational overhead

Deploying a new model with vLLM takes minutes: point it at a HuggingFace checkpoint and serve. TensorRT-LLM requires a compilation step per model per GPU type, and custom kernels for architectures not yet in the supported list. For teams running a changing model inventory, this is often the decisive factor regardless of the throughput numbers.

## When to use each

Use vLLM when you are serving open-source models that change frequently, your traffic shape is unpredictable, or you need broad architecture support across a heterogeneous fleet.

Use TensorRT-LLM when you have a fixed model and GPU fleet, traffic shape is stable, peak throughput is the primary metric, and your team has the capacity to manage compiled engines per deployment target.

## Recommendation

For most teams building on open-source models, vLLM is the right default. Start there, instrument TTFT and throughput under real traffic, and migrate the highest-volume paths to TensorRT-LLM once your traffic shape is stable enough to justify the operational overhead. Running both is not unusual at scale.
