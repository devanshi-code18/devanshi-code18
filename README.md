inference systems @ meta. i make llm inference fast and reproducible in vllm and pytorch: batch-invariant kernels, exact prefix caching, speculative decoding.

**project**: [bitexact-rl](https://github.com/devanshi-code18/bitexact-rl), true on-policy rl with vllm: sampler logprobs == trainer logprobs on 4,306,328/4,306,328 tokens over 200 grpo steps.

**merged**
- vllm: silent wrong outputs in torchao awq ([#69002](https://github.com/vllm-project/vllm/pull/69002)), torchao backend deprecation ([#69066](https://github.com/vllm-project/vllm/pull/69066)), bench serve warmups out of the prefix cache ([#66701](https://github.com/vllm-project/vllm/pull/66701)), n>1 prefill cache stats ([#66720](https://github.com/vllm-project/vllm/pull/66720))
- flash-attention: sm100 sliding-window split planning ([#3241](https://github.com/Dao-AILab/flash-attention/pull/3241))
- pytorch/ao: fork-safe, cuda-free imports ([#5088](https://github.com/pytorch/ao/pull/5088), [#5087](https://github.com/pytorch/ao/pull/5087)), `torch.equal` for ao tensors ([#5152](https://github.com/pytorch/ao/pull/5152))
- humming: sm80 w4a16 decode tiles ([#218](https://github.com/vllm-project/humming/pull/218))

**in review**
- rfc: per-request reproducible inference, `SamplingParams(reproducible=True)` ([#70917](https://github.com/vllm-project/vllm/issues/70917))
- bit-exact rl: sampler logprobs == trainer logprobs, 0 of 1.89m tokens differ over 100 grpo steps ([#70920](https://github.com/vllm-project/vllm/pull/70920))
- inkling 2 batch invariance (tp 1 on a100, h100, b200; tp 2 on h100) ([#70529](https://github.com/vllm-project/vllm/pull/70529)), prefix-cache race fix ([#70473](https://github.com/vllm-project/vllm/pull/70473))
- batch-invariant split-kv decode for triton attention: 70 -> 15 ms per token at 32k context, batch 1, qwen3-8b on a100 ([#69886](https://github.com/vllm-project/vllm/pull/69886))
- fa4 softcap: gemma-2-9b decode step at batch 32, 4k context, 63.7 -> 13.1 ms on b200 ([#3244](https://github.com/Dao-AILab/flash-attention/pull/3244))

[site](https://devanshi-code18.github.io) · [x](https://x.com/_devanshijain)
