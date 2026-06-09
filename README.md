<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" src="https://raw.githubusercontent.com/vllm-project/vllm-omni/refs/heads/main/docs/source/logos/vllm-omni-logo.png">
    <img alt="vllm-omni" src="https://raw.githubusercontent.com/vllm-project/vllm-omni/refs/heads/main/docs/source/logos/vllm-omni-logo.png" width=55%>
  </picture>
</p>
<h3 align="center">
Easy, fast, and cheap omni-modality model serving for everyone
</h3>

<p align="center">
| <a href="https://vllm-omni.readthedocs.io/en/latest/"><b>Documentation</b></a> | <a href="https://discuss.vllm.ai"><b>User Forum</b></a> | <a href="https://slack.vllm.ai"><b>Developer Slack</b></a> |
</p>

---

*Latest News* 

- [2026/01] We released [0.12.0rc1](https://github.com/vllm-project/vllm-omni/releases/tag/v0.12.0rc1) - a major RC milestone focused on maturing the diffusion stack, strengthening OpenAI-compatible serving, expanding omni-model coverage, and improving stability across platforms (GPU/NPU/ROCm), please check our latest [design](https://docs.google.com/presentation/d/1qv4qMW1rKAqDREMXiUDLIgqqHQe7TDPj/edit?usp=sharing&ouid=110473603432222024453&rtpof=true&sd=true).
- [2025/11] vLLM community officially released [vllm-project/vllm-omni](https://github.com/vllm-project/vllm-omni) in order to support omni-modality models serving.
- [2026/06] We added test case comparisons for other frameworks (sxxxng) and updated the baseline (avg+5% from 0601-0608) for the following models: 
    | Model | Testcase comparison | Baseline updates| Owner|
    | --| --|--|--|
    | Qwen3 Omni| --|--| @amy-why-3459 |
    |Qwen3 TTS  | --|--| @R2-Y |
    |Qwen Image |https://github.com/congw729/vllm-omni/pull/6|  --| @fhfuih |
    |Qwen Image Layered  | --|--| @spencerr221 |
    |Qwen Image Edit  | https://github.com/congw729/vllm-omni/pull/6|--|@fhfuih|
    |Qwen Image Edit 2511 | --|--| @fhfuih |
    |WAN 2.2 | --|--| @bjf-frz|
    |Hunyuan Image 3 | --|--| @Bounty-hunter |
    |BAGEL | --|--| @natureofnature |
    |VoxCPM2 | --|--| @Shirley125 |
    
## About

[vLLM](https://github.com/vllm-project/vllm) was originally designed to support large language models for text-based autoregressive generation tasks. vLLM-Omni is a framework that extends its support for omni-modality model inference and serving:

- **Omni-modality**: Text, image, video, and audio data processing
- **Non-autoregressive Architectures**: extend the AR support of vLLM to Diffusion Transformers (DiT) and other parallel generation models
- **Heterogeneous outputs**: from traditional text generation to multimodal outputs

<p align="center">
  <picture>
    <img alt="vllm-omni" src="https://raw.githubusercontent.com/vllm-project/vllm-omni/main/docs/source/images/vllm-omni-architecture.png" width=80%>
  </picture>
</p>