# Zhiyuan (Mark) Ma

I work on LLM post-training and evaluation at **Scale AI**. My independent research covers teacher selection in distillation, closed-form weight editing and faster decoding for coding agents.

[Research homepage](https://macoredroid.github.io/cv/) · [arXiv](https://arxiv.org/a/ma_z_5) · [ORCID](https://orcid.org/0009-0007-4759-2532) · [LinkedIn](https://www.linkedin.com/in/zhiyuanmatech/)

## Selected papers

- **[Behavioral Control and Capability Transfer with Closed-Form Weight Edits in Language Models](https://arxiv.org/abs/2612.45750)** · I computed weight edits directly from model activations. Coding agents steered toward exploration changed 54% more lines per revision than agents steered toward local fixes, with no clear gain in program scores.
- **[Disagreement and Transfer in On-Policy Distillation: Evidence from Code and Math](https://arxiv.org/abs/2611.38593)** · I used three checkpoints from a reinforcement learning run as teachers for the original 9B model. Each raised its FrontierCS score from 7.10 to over 12 in ten distillation updates. In both math comparisons, the less accurate teacher produced the more accurate student.
- **[Build Once, Ask Many](https://labs.scale.com/papers/build-once-ask-many-how-a-small-model-beat-afrontier-model-at-1of-the-cost)** · With Sara Bolouki and Darsh Khandelwal at Scale Labs, I studied how preparing evidence once changes the cost and accuracy of repeated document queries.
- **[LumoTree](https://arxiv.org/abs/2609.23900)** · I built a path-parallel verifier for recurrent hybrid models and measured decoding on one DGX Spark. [Related code](https://github.com/MaCoredroid/Lumo_FlyWheel) · [Tree scan](https://macoredroid.github.io/Lumo_FlyWheel/gdn-tree-scan.html)

| LumoTree v3 replay | Native MTP-5 | LumoTree | Decode rate change |
| --- | ---: | ---: | ---: |
| First 43 requests | 26.12 tokens/s | 28.13 tokens/s | +7.7% |
| Separate 43 requests | 27.52 tokens/s | 30.76 tokens/s | +11.8% |

Each rate pools three runs. In the ten-task live-agent study, LumoTree took longer and solved five tasks versus six for the baseline.

## Training and inference systems

I use **[@zhiyuanma-agents](https://github.com/zhiyuanma-agents)** for my NVIDIA NeMo pull requests. [Browse the patches and reviews](https://macoredroid.github.io/cv/artifacts.html#upstream).

- [NeMo RL #5930](https://github.com/NVIDIA-NeMo/RL/pull/5930) · Proposed length normalization for sequence-level rollout correction to address vanishing weights on long responses.
- [NeMo RL #4222](https://github.com/NVIDIA-NeMo/RL/pull/4222) · A closed proposal for chunked log-probability computation. In the reported 160k-token run with eight-way context parallelism, peak memory fell by about 15 GiB per GPU.
- [vLLM TreeWY RFC discussion](https://github.com/vllm-project/vllm/issues/54080#issuecomment-5626620604) · My design note explains how to verify candidate paths and commit only the accepted recurrent state.

[More experiments on coding models, reward design and evaluation](https://macoredroid.github.io/collective-intelligence/)
