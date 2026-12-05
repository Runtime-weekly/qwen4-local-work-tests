# Tested model and runtime

Official model: https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8
Pinned revision: `4d35041fcd017a5608bd83bb65388757919d029c`.

Tested December 4, 2026 on one NVIDIA DGX Spark, 128 GB shared CPU/GPU memory. FP8 weight files total 60,165,780,266 bytes. Ordinary memory-resident inference, not InferSSD. The main model has 35B parameters, roughly 3B active per token; the extra n-gram table and prediction module explain the roughly 57B stored total. These are different measurements, not interchangeable model-size claims.

SGLang image: `lmsysorg/sglang@sha256:ee7b5f2e97a68a122f172f26bbb6bc76f7f3e505999f302059364fd4d44eefaf` (arm64 qwen4 image).
SGLang 0.5.24.dev1+gcd1dc28; PyTorch 2.14.1+cu130.
Operational context 65,536; max concurrent requests 1; static memory fraction 0.60; chunked prefill 2048; FlashInfer GDN; native Qwen4 reasoning/tool parsers. Built-in NEXTN prediction: 3 steps, top-k 1, 4 draft tokens. The million-token native context was not tested. Text, tool calls, and one clean image input were exercised; audio/video input was not qualified.

Official deployment recipes:
- https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B
- https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B

Download the pinned weights using `hf download Qwen/Qwen4-35B-A3B-FP8 --revision 4d35041fcd017a5608bd83bb65388757919d029c --local-dir ./models/qwen4-fp8`.
Consult the exact architecture recipe before running; other GPUs and runtime versions are not qualified by this experiment. Keep the server loopback-only, do not expose a tool runner or unauthenticated app publicly. Model weights retain their upstream license; they are not distributed here.
