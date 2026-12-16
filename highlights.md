# 跨期精华 · 全部 A 类

共 23 篇，按板块、最新在前。由 `export_markdown.py` 每次运行重建。

## 空间音视频（3）

- **2026-12-16** [Distance-Selective Auditory Augmentation on Wireless Hearables](https://arxiv.org/abs/2612.22680) · 9/10（新意 3/3 · 影响力 2/3 · 实证 2/2 · 契合度 2/2）
  - 用对侧陈旧音频在无线助听器上做实时距离选择性增强
  - 暂无 · [卡片](issues/2026-12-16.md#a-2612.22680)
- **2026-11-13** [MESH: Multi-receiver Evaluation of Spatial Hearing across Egocentric and Allocentric Views](https://arxiv.org/abs/2611.16787) · 可作 baseline
  - 开源近4万题MESH，评测多接收器自他心空间听觉，现有模型远未过关。
  - 代码已开源 · [卡片](issues/2026-11-13.md#a-2611.16787)
- **2026-11-11** [AudioSphere: Towards Self-Supervised Spatial Audio Representation Models](https://arxiv.org/abs/2611.09275) · 可作 baseline
  - Ambisonics掩码自编码学空间表征，并发布冻结SELD评测。
  - 代码已开源 · [卡片](issues/2026-11-11.md#a-2611.09275)

## Omni 全模态模型与智能体（3）

- **2026-12-02** [LFM3 Technical Report](https://arxiv.org/abs/2612.00514) · 9/10（新意 2/3 · 影响力 3/3 · 实证 2/2 · 契合度 2/2）
  - 硬件在环重做端侧骨干与视听编解码，六个2B模型同骨干开源。
  - 仅主页 · [卡片](issues/2026-12-02.md#a-2612.00514)
- **2026-11-21** [WeMM-Video: Pushing the Frontiers of Open-Source Omni-Modal Video Understanding](https://arxiv.org/abs/2611.26409) · 扎实·影响力大 / 可作 baseline
  - 腾讯开源双语全模态视频理解模型族，1.2T与120+基准称开源SOTA
  - 代码已开源 · [卡片](issues/2026-11-21.md#a-2611.26409)
- **2026-11-13** [Duo: A Reciprocal World Model for Full-Duplex Interaction](https://arxiv.org/abs/2611.15131) · 开创性
  - 音视频全双工世界模型，边感知边生成可打断。
  - 代码已开源 · [卡片](issues/2026-11-13.md#a-2611.15131)

## 全双工与实时交互（4）

- **2026-12-09** [MIRAGE: Unlocking Proactive Video Understanding from Image Streams](https://arxiv.org/abs/2612.11602) · 9/10（新意 2/3 · 影响力 3/3 · 实证 2/2 · 契合度 2/2）
  - 用时刻精确的合成图流学习何时开口，并靠当前帧交叉注意力免去图像KV缓存。
  - 仅主页 · [卡片](issues/2026-12-09.md#a-2612.11602)
- **2026-11-13** [Decode Before You Hear: Speculative Listening for Chunk-Interleaved Full-Duplex Speech Language Models](https://arxiv.org/abs/2611.06982) · 开创性 / 可作 baseline
  - 听时用静音假设投机解码，无损加速全双工推理。
  - 暂无 · [卡片](issues/2026-11-13.md#a-2611.06982)
- **2026-11-13** [An LLM Is All You Need: Data-Efficient Adaptation to Full-Duplex, Word-Level Spoken Dialogue](https://arxiv.org/abs/2611.14774) · 可作 baseline
  - 冻住多模态LLM，约30 GPU小时做成词级全双工。
  - 暂无 · [卡片](issues/2026-11-13.md#a-2611.14774)
- **2026-11-11** [Confucius4-R2T2: A Stable-Prefix Streaming ASR Model for Real Real-Time Transcription](https://arxiv.org/abs/2611.06043) · 可作 baseline
  - 用最长稳定前缀把全上下文 ASR 变成不可回改的流式识别。
  - 代码已开源 · [卡片](issues/2026-11-11.md#a-2611.06043)

## 音频理解与生成（6）

- **2026-12-16** [cohere-transcribe-2.0: Robust speech recognition with timestamps](https://arxiv.org/abs/2612.19230) · 9/10（新意 2/3 · 影响力 3/3 · 实证 2/2 · 契合度 2/2）
  - 同一次前向用80ms CTC加10ms边界头出转写与词戳
  - 权重已开源 · [卡片](issues/2026-12-16.md#a-2612.19230)
- **2026-11-13** [ZONOS3-Mini Technical Report](https://arxiv.org/abs/2611.16525) · 可作 baseline
  - 开源端侧零样本克隆TTS，15Hz新编解码，55语WER 6.71%
  - 代码已开源 · [卡片](issues/2026-11-13.md#a-2611.16525)
- **2026-11-11** [LAION-Audio-XL: A Web-Scale Corpus and Scaling Studies for Contrastive Language-Audio Pretraining](https://arxiv.org/abs/2611.11592) · 扎实·影响力大 / 可作 baseline
  - 3.65 亿对网页级音频-文本语料，以及开源 CLAP2 的缩放研究。
  - 代码已开源 · [卡片](issues/2026-11-11.md#a-2611.11592)
- **2026-11-11** [Emilia2: A Large-Scale Dataset for Controllable Long-Form Speech Generation](https://arxiv.org/abs/2611.13614) · 扎实·影响力大 / 可作 baseline
  - 22.9 万小时多语长语音数据，支撑可控长时与多人合成。
  - 暂无 · [卡片](issues/2026-11-11.md#a-2611.13614)
- **2026-11-11** [LongCap: Hour-Scale Timestamped Audio Captioning via Chunk-wise Processing](https://arxiv.org/abs/2611.11125) · 可作 baseline / 开创性
  - 小时级带时间戳音频描述：新基准与可外推的模型。
  - 仅主页 · [卡片](issues/2026-11-11.md#a-2611.11125)
- **2026-11-11** [SPDMX: Large-Scale Open Stem Audio From Symbolic Music](https://arxiv.org/abs/2611.09140) · 可作 baseline
  - 从公有领域乐谱渲染大规模开放许可分轨音频。
  - 暂无 · [卡片](issues/2026-11-11.md#a-2611.09140)

## 第一人称与全景理解（6）

- **2026-11-23** [RoboCap-10k: A Metrically Accurate Egocentric Dataset for Robot Learning](https://arxiv.org/abs/2611.26916) · 扎实·影响力大 / 可作 baseline
  - 约一万小时单设备职业第一人称视频，含度量头手三维标注。
  - 仅主页 · [卡片](issues/2026-11-23.md#a-2611.26916)
- **2026-11-21** [HumanCOIN: A 12,500-Hour Dataset for Human Intent in Egocentric Manipulation](https://arxiv.org/abs/2611.26434) · 可作 baseline / 开创性
  - 1.25万小时自我中心操作数据，分层记录注视、肌电与脑电。
  - 仅主页 · [卡片](issues/2026-11-21.md#a-2611.26434)
- **2026-11-21** [EgoWitness: Benchmarking Instance-Level Spatial Memory and Reasoning in Egocentric Video Streams](https://arxiv.org/abs/2611.25849) · 可作 baseline / 开创性
  - 跨天跨人的实例级空间记忆基准与检索智能体。
  - 仅主页 · [卡片](issues/2026-11-21.md#a-2611.25849)
- **2026-11-19** [Evolve in Panorama, Render in View: Panoramic World State Evolution for Video World Models](https://arxiv.org/abs/2611.22733) · 开创性
  - 全景隐空间持续演化世界，再按视角渲染透视视频
  - 暂无 · [卡片](issues/2026-11-19.md#a-2611.22733)
- **2026-11-17** [HubEgo-100K: In-the-Wild Egocentric Video of Skilled Work for Robot Learning](https://arxiv.org/abs/2611.21938) · 可作 baseline
  - 开源1万小时野外职业劳动第一人称视频与同步IMU
  - 数据已开源 · [卡片](issues/2026-11-17.md#a-2611.21938)
- **2026-11-11** [RoboMoCap: A Large-Scale Whole-Body Motion Capture Dataset with Egocentric Vision for Robot Learning](https://arxiv.org/abs/2611.10994) · 可作 baseline
  - 光学动捕对齐头戴多相机，做人形全身运动与落脚评测。
  - 仅主页 · [卡片](issues/2026-11-11.md#a-2611.10994)

## 上游方法前沿（1）

- **2026-11-11** [Mental Imagery That Matters: Curing Latent Collapse in Multimodal Reasoning](https://arxiv.org/abs/2611.10423) · 开创性
  - 揭示潜空间视觉推理的心象坍缩，并用对比蒸馏使其真正生效。
  - 仅主页 · [卡片](issues/2026-11-11.md#a-2611.10423)

---

[返回目录](README.md)
