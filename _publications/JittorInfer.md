---
title: "JittorInfer: An Efficient LLM Inference Framework with Ascend NPUs"
collection: publications
pub_key: jittorinfer
permalink: /publications/jittorinfer
date: 2026-10-01
venue: 'Fundamental Research'
paperurl: 'https://doi.org/10.1016/j.fmre.2026.10.004'
bibtex: |
  @article{xiao2026jittorinfer,
    title   = {JittorInfer: An Efficient LLM Inference Framework with Ascend NPUs},
    author  = {Xiao, Zi-Kai and Zhang, Yi and Deng, Yi-Xuan and Zhang, Yang and Li, Dong-Yang and Han, Yu-Xuan and Zhang, Jia-Peng and Zhu, Zi-Xuan and Meng, Ling-Jie and Fan, Deng-Ping and Guo, Meng-Hao and Hu, Shi-Min},
    journal = {Fundamental Research},
    year    = {2026},
    doi     = {10.1016/j.fmre.2026.10.004}
  }
---

JittorInfer is a high-performance C++ inference framework for large language models on Huawei Ascend NPUs. Built around the Forch computation-graph framework, with a Rust serving front end and a C++ inference back end, it keeps graph execution and batching while giving model integration, operator optimization and service deployment their own clear extension points. It serves an OpenAI-compatible API for dense, MoE, hybrid-attention and multimodal models (Qwen3 / Qwen3 MoE, Qwen3.5, Qwen3-VL, Llama and DeepSeek-V2), with paged attention, speculative decoding, prefix caching and parallel Ascend graph compilation. Across single-card and tensor-parallel settings it delivers substantially higher throughput than vLLM-Ascend.
