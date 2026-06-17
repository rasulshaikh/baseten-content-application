---
slug: speculative-decoding-gains
title: "Speculative Decoding: How a Draft Model Cuts Latency Without Touching Quality"
primary_keyword: "speculative decoding llm latency"
cluster_id: inference-latency-optimisation
content_class: mid
---
Speculative decoding is the most underused latency optimisation in LLM inference. It does not change model quality, does not require retraining, and regularly cuts time-to-first-token by 30-50% on workloads where generation is the bottleneck [S4]. The reason more teams are not running it is that the setup requires a second model and the performance gain depends heavily on how well that model matches your traffic.

## How it works

Standard autoregressive decoding generates one token per forward pass. Each forward pass costs the same regardless of how predictable the next token is. Speculative decoding breaks this constraint.

A small draft model (typically 1-7B parameters) generates K candidate tokens in one pass. The target model then verifies all K tokens in a single parallel forward pass. If the draft model was correct, you get K tokens for the cost of roughly one large model pass plus one small model pass [S4]. If the draft model was wrong at position J, you accept tokens 1 through J-1 and regenerate from J. You never produce an incorrect token from the target model's perspective.

## Where the gain comes from

The verification pass over K tokens is not K times slower than a single-token pass because the attention computation over K positions parallelises across Tensor Cores. The arithmetic cost of verification scales sub-linearly with K for typical K values of 4-8 [S4]. The draft model is small enough that its generation cost is negligible relative to the target model.

## What determines the acceptance rate

The gain from speculative decoding is entirely determined by how often the draft model predicts correctly. Acceptance rates above 80% produce large latency reductions; rates below 60% barely break even [S4]. Acceptance rate depends on how closely your draft model's distribution matches the target model's distribution on your specific traffic. Domain-matched draft models consistently outperform generic small models on specialised workloads.

## When it helps most

Speculative decoding improves latency most at low-to-medium batch sizes where the target model is not fully utilising the GPU. At high batch sizes, the GPU is already saturated and speculative decoding adds overhead without proportional gain. The target workload is latency-sensitive serving at moderate concurrency, not maximum throughput operation.

## How to evaluate it

Run your target model at your operating concurrency, measure P50 and P99 TTFT as baseline. Add the draft model and measure acceptance rate over a production traffic sample. If acceptance rate exceeds 70% and your P99 TTFT drops meaningfully, keep it. If acceptance rate is low, try a domain-matched draft model before concluding it does not fit your workload.
