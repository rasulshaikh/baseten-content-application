---
slug: fp8-quantization-tradeoffs
title: "FP8 Quantisation for LLM Inference: Accuracy, Throughput and What You Actually Lose"
primary_keyword: "fp8 quantization llm inference"
cluster_id: inference-quantisation
content_class: mid
---
FP8 quantisation is now supported natively on H100 hardware and the default recommendation for production inference in most serving frameworks. Understanding what you actually trade when you drop from FP16 to FP8 determines whether it is the right call for your workload.

## What FP8 changes at the hardware level

H100 GPUs implement FP8 in the Tensor Core path, meaning FP8 matrix multiplications run at 2x the theoretical throughput of FP16 on the same silicon [S1]. Memory bandwidth pressure drops proportionally because the activations and weights transferred per operation are half the size. Both effects compound: more compute available, less data to move.

## Where the accuracy loss shows up

On standard benchmarks (MMLU, HumanEval, GSM8K), FP8 models score within 0.5-1% of their FP16 counterparts when calibrated correctly [S1]. The loss concentrates on tasks that depend on precise activation values across long context: multi-step reasoning chains, retrieval-heavy prompts, and tasks where small logit differences between tokens matter.

FP8 reduces memory bandwidth pressure by 40% compared to FP16 at matched batch sizes, which is the primary driver of throughput gains at memory-bound operating points.

## Calibration matters more than precision format

The difference between a good FP8 deployment and a bad one is calibration data quality. Static quantisation with a representative calibration set produces much better results than naive per-tensor scaling. Use production traffic samples for calibration, not synthetic prompts.

## When to use FP8

Use FP8 for chat, code completion, and document tasks where your eval set confirms quality is maintained. Validate on summarisation and structured extraction tasks before committing. For high-stakes or long-context workloads, benchmark on your own eval set before deploying to production.

## Recommendation

FP8 is the right default for most production inference workloads on H100 hardware. Enable it, run your benchmarks, and stay on FP16 only for the specific tasks where your evaluation shows measurable regression.
