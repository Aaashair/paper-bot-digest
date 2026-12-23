# 第 4 板块 · 音频理解与生成

*Audio Understanding & Generation*

> 语音/音频大模型（含纯音频侧推理、工具调用与语音能动性）、TTS/音效/音乐生成、语音-文本对齐与 tokenizer、大规模高质量语音数据集与管线

共 6 篇 A、94 篇 B；由 `export_markdown.py` 每次运行从 `runs/issues.json` 重建，请勿手改。

## A 类（6）

- **2026-12-16** · [cohere-transcribe-2.0: Robust speech recognition with timestamps](https://arxiv.org/abs/2612.19230) · [第 14 期卡片](../issues/2026-12-16.md#a-2612.19230)
  - 同一次前向用80ms CTC加10ms边界头出转写与词戳
  - Model/Weights / Method · 权重已开源 · Cohere
  - 技术关键词：word-level timestamps · forced aligner · automatic language identification
- **2026-11-13** · [ZONOS3-Mini Technical Report](https://arxiv.org/abs/2611.16525) · [第 2 期卡片](../issues/2026-11-13.md#a-2611.16525)
  - 开源端侧零样本克隆TTS，15Hz新编解码，55语WER 6.71%
  - Tech Report / Model/Weights · 代码已开源
  - 技术关键词：latent MoE · ZAC-1 · zero-shot voice-cloning
- **2026-11-11** · [LAION-Audio-XL: A Web-Scale Corpus and Scaling Studies for Contrastive Language-Audio Pretraining](https://arxiv.org/abs/2611.11592) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.11592)
  - 3.65 亿对网页级音频-文本语料，以及开源 CLAP2 的缩放研究。
  - Dataset / Model/Weights · 代码已开源
  - 技术关键词：CLAP2 · NaFlex · contrastive
- **2026-11-11** · [Emilia2: A Large-Scale Dataset for Controllable Long-Form Speech Generation](https://arxiv.org/abs/2611.13614) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.13614)
  - 22.9 万小时多语长语音数据，支撑可控长时与多人合成。
  - Dataset / Benchmark · 暂无
  - 技术关键词：AR · NAR · long-form speech generation
- **2026-11-11** · [LongCap: Hour-Scale Timestamped Audio Captioning via Chunk-wise Processing](https://arxiv.org/abs/2611.11125) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.11125)
  - 小时级带时间戳音频描述：新基准与可外推的模型。
  - Method / Benchmark · 仅主页
  - 技术关键词：TAC · self-distillation · timestamped audio captioning
- **2026-11-11** · [SPDMX: Large-Scale Open Stem Audio From Symbolic Music](https://arxiv.org/abs/2611.09140) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.09140)
  - 从公有领域乐谱渲染大规模开放许可分轨音频。
  - Dataset · 暂无
  - 技术关键词：source separation · stem-conditioned synthesis · MIDI-to-audio

## B 类（94）

| 日期 | 标题 | 核心改动 | 类型 | 方法族 | 副板块 | 代码/数据 |
| --- | --- | --- | --- | --- | --- | --- |
| [2026-12-23](../issues/2026-12-23.md) | [DragAV: Motion-Controllable Joint Audio-Video Generation](https://arxiv.org/abs/2612.34078)<br><sub>Shanghai Jiao Tong University / Shanghai Innovation Institute / Hong Kong Polytechnic University</sub> | 按模态分别注入与自身时间网格对齐的运动条件 | Method / Dataset | 架构与流式 / 数据与评测 | — | [代码已开源](https://github.com/guangzhaoli/DragAV) |
| [2026-12-23](../issues/2026-12-23.md) | [Towards End-to-End Conversational Multi-Talker Speech-to-Speech Translation](https://arxiv.org/abs/2612.30247)<br><sub>Amazon / The University of Texas at Dallas · ICLR 2027</sub> | 单流预测说话人剖面与语义token，端到端翻译多人对话语音。 | Method / Dataset | 架构与流式 / 数据与评测 | — | 暂无 |
| [2026-12-23](../issues/2026-12-23.md) | [Reinforcement Learning for Music Generation with Pairwise Reward Modeling](https://arxiv.org/abs/2612.32933)<br><sub>NVIDIA/University of Texas at Austin · ICLR 2027 Submission</sub> | 用成对偏好概率替代逐点打分，做文生音乐强化学习。 | Method | 在线强化学习 | — | [仅主页](https://zhishengzheng.com/duetjudge) |
| [2026-12-23](../issues/2026-12-23.md) | [InterStem: Joint Variable-Stem Modeling for Simultaneous Music Generation and Separation](https://arxiv.org/abs/2612.31840)<br><sub>MERL · TISMIR (under review)</sub> | 共享DiT一次并行去噪可变音轨，用IST与SRoPE对齐跨轨。 | Method | 架构与流式 | — | [仅主页](https://merl.com/research/highlights/interstem) |
| [2026-12-23](../issues/2026-12-23.md) | [PATHOS-TTS: Path-Specific Causal Emotion Editing Through Instruction Planning and Native Acoustic Conditioning](https://arxiv.org/abs/2612.33294)<br><sub>AAAI 2027</sub> | 五字段规划配合原生声学条件传输，跨阶段保持目标情感。 | Method | 架构与流式 | — | [代码已开源](https://github.com/MM-Speech/PATHOS-TTS) |
| [2026-12-23](../issues/2026-12-23.md) | [TS-Encoder: Target-Speaker-Aware Speech Encoding for Speech LLMs in Overlapping Speech](https://arxiv.org/abs/2612.33382)<br><sub>Xiamen University / The Chinese University of Hong Kong, Shenzhen / Nanjing University</sub> | 编码期用门控参考聚焦目标说话人，免波形重建 | Method | 架构与流式 | — | 暂无 |
| [2026-12-19](../issues/2026-12-19.md) | [LIVoice-Simul Technical Report](https://arxiv.org/abs/2612.26159) | 开源0.6B/4B流式同传，用读写提交和GAP衡量播放连续性。 | Tech Report / Model/Weights | 架构与流式 | — | [代码已开源](https://github.com/Tencent/LIVoice-Simul) |
| [2026-12-19](../issues/2026-12-19.md) | [Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models](https://arxiv.org/abs/2612.25816)<br><sub>The Chinese University of Hong Kong, Shenzhen/Tencent Hunyuan/Amphion Technology Co., Ltd.</sub> | 测试时把全历史教师蒸馏进少量快速权重，控制长语音对话隐含回复。 | Method | 在线蒸馏 / 推理范式 | — | [代码已开源](https://github.com/JensenYX/SOFT) |
| [2026-12-16](../issues/2026-12-16.md) | [WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models](https://arxiv.org/abs/2612.18324)<br><sub>Zhejiang University / Token Foundry, Alibaba Group</sub> | 用波形把冻结TTS似然变成奖励，再用GRPO蒸馏LALM表现力。 | Method | 在线强化学习 | — | [未检测](https://github.com/MM-Speech/WaveRL) |
| [2026-12-16](../issues/2026-12-16.md) | [AFTER: Intrinsic Alignment Feedback for Robust and Alignment-Aware Text-to-Speech](https://arxiv.org/abs/2612.21839)<br><sub>X-LANCE Lab, Shanghai Jiao Tong University / MoE Key Lab of Artificial Intelligence / Jiangsu Key Lab of Language Comput</sub> | 冻结TTS上用每头GMM-HMM软掩码解码并校准对齐 | Method | 架构与流式 | 全双工与实时交互 | [仅主页](https://x-lance.github.io/AFTER/) |
| [2026-12-16](../issues/2026-12-16.md) | [Note to Self: Grounded Entity Memory for Conversational ASR](https://arxiv.org/abs/2612.23471)<br><sub>AAAI 2027</sub> | 用通话假设自写实体，靠声学检索软注入冻结识别器。 | Method | 架构与流式 | — | 暂无 |
| [2026-12-16](../issues/2026-12-16.md) | [StemCue: Editor-Controlled Video-to-Audio Generation with Per-Stem Timelines for Film Post-Production](https://arxiv.org/abs/2612.17710)<br><sub>University of Texas at Austin/Netflix</sub> | 为每条影视音效分轨加入三态帧级时间线。 | Method | — | — | [仅主页](https://jiufengsc.github.io/StemCue/) |
| [2026-12-16](../issues/2026-12-16.md) | [LISTEN: A General Listwise Speech Reward Model with Test-Time Position Debiasing](https://arxiv.org/abs/2612.20609)<br><sub>AAAI 2027</sub> | 可变基数列表式语音奖励，测试时置换平均去掉位置偏置。 | Method | 数据与评测 | — | 暂无 |
| [2026-12-16](../issues/2026-12-16.md) | [Think Acoustically, Speak Expressively: Zero-Resource Agent-Driven Synthesis for Controllable Speech Dialogue](https://arxiv.org/abs/2612.21454)<br><sub>AAAI 2027</sub> | 多智能体闭环生成可实现情感控制，并训练先规划再发声的对话模型。 | Method | 数据与评测 | — | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [MOSmaxxing: On the Pitfalls of Optimizing Predicted Speech Quality Scores](https://arxiv.org/abs/2612.16096)<br><sub>MERL</sub> | 对抗扰动与TSE微调表明，抬高预测MOS并不稳定提升听感 | Method | 数据与评测 | — | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets](https://arxiv.org/abs/2612.14317)<br><sub>Adventists AI / Zhejiang University / University of Virginia</sub> | 固定预算下测量十种语音生成目标谁更容易被写中 | Method / Model/Weights | 数据与评测 / 架构与流式 | 全双工与实时交互 | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [Decoupled Dual-Consumer Manifold Distillation: Accelerating Frozen Hierarchical Speech Models](https://arxiv.org/abs/2612.13983)<br><sub>Jinan University</sub> | 用双头流形蒸馏截断冻结语音模型的串行RVQ | Method / System/Code | 架构与流式 | — | [代码已开源](https://github.com/tangdoou/DCMD-Bridge) |
| [2026-12-12](../issues/2026-12-12.md) | [Mid-Layer Speech Alignment: From 2.4-Second Closed-Form Ridge to Local Full-Duplex Tool-Using Voice Agents](https://arxiv.org/abs/2612.14970) | 语音注入冻结LLM中间层，闭式岭回归再蒸馏46MB桥 | Method / Model/Weights | 架构与流式 | 全双工与实时交互 | [代码已开源](https://github.com/aswincsekar/l3-voice) |
| [2026-12-12](../issues/2026-12-12.md) | [AudioMixdown: Specialize with Multi-Reward RL, Then Distill into One Video-to-Audio Generative Model](https://arxiv.org/abs/2612.16135)<br><sub>Georgia Institute of Technology/Dolby Laboratories</sub> | 分域多奖励RL训专家，再路由蒸馏成单一V2A模型 | Method / Model/Weights | 在线强化学习 / 在线蒸馏 | — | [仅主页](https://sichenzhu.github.io/audiomixdown) |
| [2026-12-09](../issues/2026-12-09.md) | [SkyAudio-V1: Full-Scene Audio Understanding, Generation, and Editing](https://arxiv.org/abs/2612.11830)<br><sub>Skywork AI</sub> | 三目标连续分词器接Transfusion，统一全场景音频理解、生成与编辑。 | Model/Weights / Benchmark | 架构与流式 / 数据与评测 | — | [未检测](https://github.com/SkyworkAI/SkyAudio-V1) |
| [2026-12-09](../issues/2026-12-09.md) | [Rethinking Text-First Pretraining for Audio Language Models](https://arxiv.org/abs/2612.06721)<br><sub>NAVER CLOUD / KAIST / University of Richmond · ICLR 2027 (submission)</sub> | 配平预算后，从零联合预训练比文本优先续训更均衡 | Method | — | — | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [Spero-1: An open-weight English text-to-speech system with zero-MOS post-training, defect-gated synthesis, and lossless Triton serving](https://arxiv.org/abs/2612.08475) | 用WiSE-FT锚点和零MOS物理奖励后训练两个英语音色 | Model/Weights / System/Code | 在线强化学习 / 离线对齐 | — | [未检测](https://github.com/0daycloud/spero-1) |
| [2026-12-09](../issues/2026-12-09.md) | [VoXtream3: Efficient Streaming Multilingual TTS](https://arxiv.org/abs/2612.07804)<br><sub>KTH Royal Institute of Technology</sub> | 混合头四步预测32码本，分解共享音素做80语流式TTS | Model/Weights / Method | 架构与流式 | — | [未检测](https://github.com/herimor/voxtream) |
| [2026-12-09](../issues/2026-12-09.md) | [Mocktail2Vec: Speech Pretraining Without Isolated Sources](https://arxiv.org/abs/2612.09175)<br><sub>Technion</sub> | 不见孤立声源，用多流重组去匹配各混合的教师表征 | Method / Model/Weights | — | — | 暂无 |
| [2026-12-05](../issues/2026-12-05.md) | [Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech](https://arxiv.org/abs/2612.05410)<br><sub>Manifestro</sub> | 无文本对话预训练后，用零初始化前缀学会朗读 | Model/Weights / Method | 数据与评测 | — | [权重已开源](https://github.com/Manifestro/caesura) |
| [2026-12-05](../issues/2026-12-05.md) | [Reveal Time Distribution Distillation: Accelerating Masked Diffusion Text to Speech](https://arxiv.org/abs/2612.05282)<br><sub>IIT Madras (SPRING Lab)</sub> | 把32-call教师在各单元揭示时刻的软后验蒸馏进少调用LoRA。 | Method | — | — | 暂无 |
| [2026-12-05](../issues/2026-12-05.md) | [2D Learned Speech Compression with Content-Adaptive Time-Frequency Modeling](https://arxiv.org/abs/2612.04940)<br><sub>Shanghai Jiao Tong University · ICLR 2027 (submission)</sub> | 把复谱时频场做二维学习压缩，单模型覆盖三种采样率 | Method | 架构与流式 | — | 暂无 |
| [2026-12-05](../issues/2026-12-05.md) | [Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions](https://arxiv.org/abs/2612.04027)<br><sub>Idiap Research Institute / EPFL / Brno University of Technology</sub> | 用[OPT]隐状态点积替代固定槽位，统一任意选项音频决策 | Method / Model/Weights | 架构与流式 | — | 未检测 |
| [2026-12-02](../issues/2026-12-02.md) | [SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711)<br><sub>NVIDIA</sub> | 混合线性注意力扩到16B，并加时间对齐音频流与跨潜空间蒸馏 | Model/Weights / Method | 架构与流式 | — | [代码已开源](https://github.com/NVlabs/Sana) |
| [2026-12-02](../issues/2026-12-02.md) | [S3-S2ST: Semantically Supervised Streaming Speech-to-Speech Translation](https://arxiv.org/abs/2610.36777)<br><sub>Shanghai Jiao Tong University / Shanghai Innovation Institute / Alibaba Token Foundry</sub> | 把句级语音对变成语义增量样本，用可调阈值决定何时提交译文。 | Model/Weights / Method | 架构与流式 | — | [代码已开源](https://github.com/zhaoyx239/S3-S2ST) |
| [2026-12-02](../issues/2026-12-02.md) | [CaDiS: Causal Diffusion Transformer for Streaming Speech Generation](https://arxiv.org/abs/2611.38447)<br><sub>Adobe Research / University of Rochester · ICLR 2027 Conference Submission</sub> | 把双向语音扩散模型收成四步块因果流式TTS与VC | Method | 架构与流式 | — | [仅主页](https://cadis.pages.dev) |
| [2026-12-02](../issues/2026-12-02.md) | [Query-Oriented and Reasoning-Aware Perception for Versatile Speech Understanding](https://arxiv.org/abs/2612.01740)<br><sub>The Chinese University of Hong Kong · ICLR 2027 submission</sub> | 用答对奖励训练感知器：先按问题选语音切面，再写给冻结大模型的描述。 | Method | 在线强化学习 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [Mureka-Synth: Unified Zero-Shot Synthesis of Singing Voices and Instruments](https://arxiv.org/abs/2612.01613)<br><sub>Mureka AI</sub> | 共享潜空间与双音高接口，统一零样本歌声和独奏合成 | Tech Report / Method | 架构与流式 | — | [仅主页](https://mureka-synth.github.io) |
| [2026-12-02](../issues/2026-12-02.md) | [MuLaCover: Flexible Cover Song Generation via Symbolic Lead Sheet Control](https://arxiv.org/abs/2610.26684)<br><sub>MuLa Labs / Vera Praxis Lab · NeurIPS 2026 poster</sub> | 用BPM归一化符号主旋律谱对成曲模型做免对齐翻唱控制 | Method / System/Code | — | — | [代码已开源](https://mulalabs.ai/mulacover/) |
| [2026-12-02](../issues/2026-12-02.md) | [TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models](https://arxiv.org/abs/2611.36091)<br><sub>Institute of Automation, Chinese Academy of Sciences; University of Chinese Academy of Sciences</sub> | 冻结TTS对学生自生成语音做分块尾部NLL蒸馏 | Method | 在线蒸馏 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [TeleSound-Codec: High-Fidelity General Audio Coding Under 1kbps via Language-Grounded Supervision and Scalable Generative Modeling](https://arxiv.org/abs/2602.00648)<br><sub>Institute of Artificial Intelligence, China Telecom (TeleAI) · ACM Multimedia 2026</sub> | 用LLM监督语义编码，并用流匹配解码器做到0.275kbps通用音频。 | Method | 架构与流式 | — | [仅主页](https://aisaka0v0.github.io/codec_demo/) |
| [2026-12-02](../issues/2026-12-02.md) | [Dr.EMO: De-biased Reward Optimization for Emotionally Expressive Text-to-Speech](https://arxiv.org/abs/2612.01849)<br><sub>Northeastern University/Kunming University of Science and Technology</sub> | 用人工筛选合成语音训练去偏情感奖励，并做多目标GRPO后训练。 | Method / Dataset | 在线强化学习 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [SongSculpt: Plan-Conditioned Fine-Grained Song Generation via Structured Temporal Planning](https://arxiv.org/abs/2611.37668)<br><sub>Tencent; Tsinghua University</sub> | 用可修订的结构化时间计划驱动分段分轨歌曲生成。 | Method | 离线对齐 / 架构与流式 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [MusicSTAR: Structure-Aware Temporal Attention Routing for Song Generation from a Single Long Caption](https://arxiv.org/abs/2611.37719)<br><sub>Shenzhen International Graduate School, Tsinghua University/WeChat AI, Tencent · ICLR 2027（投稿）</sub> | 单条长描述下用段落注意力路由做无时间戳歌曲生成 | Method | 离线对齐 / 架构与流式 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [Where More Than Which: Distilling Tag-Contrastive Guidance for Non-Verbal Vocalizations](https://arxiv.org/abs/2611.35660)<br><sub>Alibaba Group (China), Nanyang Technological University</sub> | 把仅改标签的对比蒸馏进流匹配目标，普通解码提升类别实现 | Method | — | — | [代码已开源](https://coding-sharks.github.io/TCG-VoxCPM2-demo/) |
| [2026-12-02](../issues/2026-12-02.md) | [TranscribePsy-250M: Pareto-Optimal Multilingual Speech Recognition for On-Device Use](https://arxiv.org/abs/2612.01891) | 剪枝蒸馏 Parakeet，发布 254M 端侧多语 ASR | Model/Weights / Tech Report | — | — | [仅主页](https://github.com/tether-ai-research/qvac-transcribepsy) |
| [2026-11-28](../issues/2026-11-28.md) | [TigerTTS: Draft-Guided Multi-Frame Parallel Speech-Token Language Model for Fast and Robust Text-to-Speech](https://arxiv.org/abs/2611.34241)<br><sub>Wiz Holdings Pte. Ltd.</sub> | 整句NAR草稿按帧注入，LLM每步并行预测12个token。 | Method / System/Code | 架构与流式 | — | 暂无 |
| [2026-11-25](../issues/2026-11-25.md) | [LiveAudio: From Bidirectional to Autoregressive Diffusion for Real-Time Streaming Video-to-Audio Generation](https://arxiv.org/abs/2611.30714)<br><sub>Tsinghua University / Monash University / Renmin University of China</sub> | 把双向视频到音频模型转成四步实时分块生成器 | Method / System/Code | 架构与流式 | — | [仅主页](https://streamaudio.github.io/) |
| [2026-11-25](../issues/2026-11-25.md) | [MusicListenBench: Can Audio LLMs Hear the Difference Yet?](https://arxiv.org/abs/2611.29375)<br><sub>Singapore University of Technology and Design/University of Venice · ICLR 2027 Conference Submission</sub> | 成对FLIP/STAY听辨，分开音乐变化与纯声响变化 | Benchmark | 数据与评测 / 在线强化学习 | — | [代码已开源](https://github.com/AMAAI-Lab/MusicListenBench) |
| [2026-11-25](../issues/2026-11-25.md) | [SoundWeaver: Compositional Warm-Starting for Text-to-Audio Diffusion Serving](https://arxiv.org/abs/2603.07865)<br><sub>University of Illinois Urbana-Champaign/Assured Intelligence · ICLR 2027 Conference Submission</sub> | 跨缓存片段拼成声学先验，自适应热启动文生音频扩散 | Method / System/Code | — | — | 暂无 |
| [2026-11-25](../issues/2026-11-25.md) | [BiSAT: Bidirectionally Aligned Semantic-Acoustic Tokenization for Speech Language Models](https://arxiv.org/abs/2611.30723)<br><sub>Japan Advanced Institute of Science and Technology</sub> | 双分支共享索引，把声学与语义收成单流词元 | Method | 架构与流式 | — | [仅主页](https://seekmind-lab.github.io/bisat-demo) |
| [2026-11-25](../issues/2026-11-25.md) | [SonicRender: Structured and Time-Grounded Rendering of Multi-Event Audio Scene Generation](https://arxiv.org/abs/2611.30241)<br><sub>Kling AI / The Chinese University of Hong Kong / Tsinghua University</sub> | 用场景图绑定声源与时间窗，并以绝对帧坐标一次生成多事件混合。 | Method | 架构与流式 | — | [仅主页](https://caiyunrui.github.io/SonicRender) |
| [2026-11-25](../issues/2026-11-25.md) | [Tenlai-TTS 2.0: Continuous-Representation LLM-Based TTS System with End-to-End Training](https://arxiv.org/abs/2611.29226)<br><sub>Tencent Yuanbao / Tencent Ethereal Audio Lab</sub> | 用有闭式信息率上界的高斯瓶颈端到端训练连续语音TTS | Method / Tech Report | 架构与流式 | — | [仅主页](https://tenlai-tts.github.io/Tenlai-TTS-2.0/) |
| [2026-11-25](../issues/2026-11-25.md) | [Reproducing the Speech Labels of Qwen3-Omni's Talker: Mimi in bf16, and a Last-Frame Pitfall](https://arxiv.org/abs/2611.32286)<br><sub>The Chinese University of Hong Kong, Shenzhen</sub> | 钉死Talker标签为moshi bf16 Mimi，填充末帧去掉噪声 | System/Code / Tech Report | — | — | [代码已开源](https://github.com/elpsykongloo/qwen3-omni-talker-finetune) |
| [2026-11-23](../issues/2026-11-23.md) | [SLP-Bench: Evaluating and Improving Acoustic Claims of Reasoning Audio Language Models on Clinical Speech](https://arxiv.org/abs/2611.27810)<br><sub>Callyope · ICASSP 2027 workshop (submitted)</sub> | 用临床感知评分核验推理音频模型思维链中的声学断言。 | — | — | — | 暂无 |
| [2026-11-23](../issues/2026-11-23.md) | [PromptTTSD: Controllable Text to Spoken Dialogue Synthesis with Open-Ended Text Descriptions](https://arxiv.org/abs/2611.27601)<br><sub>BUPT / BIGAI</sub> | 从有声书抽八千小时对话，用开放式风格描述做可控多轮TTS。 | — | — | — | 暂无 |
| [2026-11-23](../issues/2026-11-23.md) | [Neural Defend ARCAS 290M: A Robust Foundation Model for AI-Generated Audio Detection](https://arxiv.org/abs/2611.27784) | 封闭 290M 音频深伪检测器，在十个公开测试集上零样本评测。 | — | — | — | 暂无 |
| [2026-11-23](../issues/2026-11-23.md) | [EAF-TTS: Rethinking Codec-Latent Coordinates for Flow TTS](https://arxiv.org/abs/2611.27214)<br><sub>AI Lab, Country Garden Services Group</sub> | 用无参数 ZCA 校正 Flow TTS 的 codec 隐空间坐标。 | — | — | — | 暂无 |
| [2026-11-21](../issues/2026-11-21.md) | [When Sounds Turn Heads: Recovering Event Timing That Audio LLMs Fail to Say](https://arxiv.org/abs/2611.25960)<br><sub>KAIST</sub> | 音频LLM内部头已跟踪事件时刻，无训练解码可纠时戳 | — | — | — | 暂无 |
| [2026-11-21](../issues/2026-11-21.md) | [Joint Language Modeling for In-the-Wild Speech-Scene Generation with Distinct Token Representations](https://arxiv.org/abs/2611.25503)<br><sub>Seoul National University</sub> | 语音与环境分流通用、交错LLM生成野外语音场景 | — | — | — | 暂无 |
| [2026-11-21](../issues/2026-11-21.md) | [From Attention to Semantics: Detecting and Mitigating Sound Event Hallucinations in Large Audio-Language Models](https://arxiv.org/abs/2611.25789)<br><sub>SJTU; OPPO · ICLR 2027 (desk rejected)</sub> | 用语义支撑检测并差分掩蔽缓解声音事件幻觉 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Great Listeners, Poor Decision-Makers: Rethinking Agentic Audio AI](https://arxiv.org/abs/2611.23847) | 指出语音代理瓶颈在决策，显式门控将旁话执行从41%降至约10% | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Beyond Co-Generation: Rethinking Jointness in Joint Audio-Video Generation](https://arxiv.org/abs/2611.22857)<br><sub>KAIST · Preprint</sub> | 用欠指定prompt检验T2AV是否真有跨模态协同 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Social Signal Bench: Evidence-Weighted Evaluation of Co-occurring Social Signals in Video and Audio](https://arxiv.org/abs/2611.22704)<br><sub>Interhuman AI · Preprint</sub> | 47小时音视频社交信号基准，提出证据加权F1 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [21Codec: Decoder-side Speaker Control for Text-to-Speech](https://arxiv.org/abs/2611.24094)<br><sub>Leiden University LIACS · ICASSP 2027 (submitted)</sub> | 流式codec从token去说话人、解码端条件控制音色 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [High-Fidelity Binarized Neural Vocoder](https://arxiv.org/abs/2611.22593)<br><sub>Institute of Acoustics, CAS · IEEE TASLP 2026</sub> | 混合精度二值神经声码器，音质接近部分全精度基线 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Harmonic Circuit: Chord Progression Lies in a Sparse Principal Information Flow in Symbolic Music Models](https://arxiv.org/abs/2611.24453)<br><sub>MBZUAI · NeurIPS 2026 Workshop on Interpretability for Discovery</sub> | 在ChatMusician/MuPT中定位驱动I–V–I终止的稀疏电路 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Location Matters: Layer-wise Prompt Conditioning for Voice--Style Disentanglement in Text-to-Speech](https://arxiv.org/abs/2611.24125)<br><sub>Leiden University LIACS · ICASSP 2027 (submitted)</sub> | 系统比较TTS中声线与风格prompt的注入层位置 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Learning from Distribution: Rethinking One-Hot Supervision for ASR and QA in Speech Language Models](https://arxiv.org/abs/2611.20436)<br><sub>Nankai University; Xingchen AGI Lab (China Telecom)</sub> | 用文本LLM条件分布替代one-hot，缓解ASR训练伤害口语QA | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Factorized Self-Supervised Speech Tokenization](https://arxiv.org/abs/2611.18898)<br><sub>Ubisoft La Forge; Mila; Stellenbosch University · NeurIPS 2026</sub> | 线性因式分解自监督语音分词，去掉说话人后token更稳、TTS更好 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Beyond Controllability: Speaker Diversity in Instruction-Guided Text-to-Speech](https://arxiv.org/abs/2611.19030)<br><sub>National Taiwan University; NVIDIA · ACL ARR 2026</sub> | 审计七个指令TTS的说话人多样性及其与可控性的分裂。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Decode Early, Verify Late: Streaming Offline Speech Recognizers Without Accuracy Loss](https://arxiv.org/abs/2611.20064)<br><sub>Nari Labs</sub> | 无训练框架让离线ASR流式出final，精度几乎等于greedy离线。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [A Systematic Study of Cross-Token Transfer for Data-Efficient Non-Verbal Text-to-Speech](https://arxiv.org/abs/2611.19145)<br><sub>Meta</sub> | 系统验证非言语语音合成里跨符号迁移能省目标样本。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [AudioTrace: File-Level Membership Detection for Audio Large Language Models](https://arxiv.org/abs/2611.21088)<br><sub>University of Cambridge</sub> | 提出无标注条件下音频文件级成员推断及配套受控基准。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Think2Listen: Evidence-Centric Learning For Agentic Audio Understanding With LALMS](https://arxiv.org/abs/2611.21083)<br><sub>ICLR 2027 submission</sub> | 用证据驱动的智能体循环改进大音频语言模型的多步推理。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Sada-ASR: A Production Multidialectal Arabic Speech Recognition System](https://arxiv.org/abs/2611.19512) | 生产级多方言阿拉伯ASR，120小时评测优于11个商用系统。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [No-Shot Text-to-Speech: Limitations of Zero-Shot TTS and its Evaluation Methods in Representing Queer and Transgender Voices](https://arxiv.org/abs/2611.20822)<br><sub>KTH; UC Berkeley · Interspeech 2026</sub> | 评估零样本TTS对酷儿与跨性别声音的复现及自动指标失配。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Rethinking Post-Training for Expressive Zero-Shot Text-to-Speech](https://arxiv.org/abs/2611.19787) | 三段后训练使零样本音色克隆按文本改写表达韵律。 | — | 离线对齐 / 在线强化学习 | — | 暂无 |
| [2026-11-15](../issues/2026-11-15.md) | [Opus-Chat: Exploring How Speech Language Models Remember and Think](https://ieeexplore.ieee.org/abstract/document/11782816/)<br><sub>IEEE TASLP 2026</sub> | OpusLM后续开源SpeechLM族，接推理式口语对话并谈记忆。 | — | — | — | 暂无 |
| [2026-11-15](../issues/2026-11-15.md) | [CoTTAGE: An Explainable Judge for Text-to-Audio Generation](https://arxiv.org/abs/2611.17644)<br><sub>NTU / Amazon AGI · ACL ARR 2026 August</sub> | 可解释TTA评判器，SFT后再用Thurstone-RL对齐人类 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Human-Likeness and Conversational Preference Diverge for Synthesized Agent Speech in Customer-Service Calls](https://arxiv.org/abs/2611.16051)<br><sub>Fluid Concepts Research</sub> | 客服合成语音的拟人度与愿不愿聊它并不一致 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Scaffolding Self-Transduction with Alignment Attention Mask for Aligner-Encoder ASR](https://arxiv.org/abs/2611.15087)<br><sub>NTT · IEEE SLT 2026</sub> | 用强制对齐掩码脚手架Aligner，揭示对齐推断瓶颈 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Speech Tokenizers are Vulnerable: Transferable Semantic Attack and Robust Tokenizer](https://arxiv.org/abs/2611.14929)<br><sub>NeurIPS 2026</sub> | 可迁移语义攻击揭示语音分词器脆弱，并提出ROSETok | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Right Answers, Inconsistent Evidence: Source-Level Counterfactual Auditing of Large Audio-Language Models](https://arxiv.org/abs/2611.15463)<br><sub>ICASSP 2027 (submitted)</sub> | 答对也可证据乱序：6.3%正确样本过不了声源反事实审计 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [RSE-TTS: Compact Text-to-Speech through Shared Text-Aware Reference Encoding and Generation](https://arxiv.org/abs/2611.15464) | 共享TTS骨干作参考编码器，1.18亿英配音优于同级克隆 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Can Music Generation Models Tap Along? Evaluating Generative Approaches to Beat Tracking](https://arxiv.org/abs/2611.14971)<br><sub>McGill CIRMMT / NYU / MBZUAI</sub> | 用MusicGen生成同步打击乐来做节拍跟踪，GTZAN接近SOTA | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Harmony: Bridging Audio Understanding and Editing through Agentic Collaboration](https://arxiv.org/abs/2611.14724)<br><sub>WPI / UT Dallas</sub> | LLM规划+工具协同做自然语言音频编辑，MMAE精确匹配22.6% | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Hy ASR 3.0 Technical Report](https://arxiv.org/abs/2611.14908)<br><sub>Tencent Hunyuan · Technical Report</sub> | 腾讯混元LLM式ASR，覆盖中英粤与方言。 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [DeALR: Decoupled Audio-Latent Optimization with Acoustic Backtracking for Test-Time Reasoning](https://arxiv.org/abs/2611.15439)<br><sub>HKUST(GZ)</sub> | 测试时声学回溯+置信度策略梯度，让冻结LALM重访音频 | — | 推理范式 | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Text Grouping Changes Completion-Time Comparisons in Long-Form Simultaneous Speech Translation](https://arxiv.org/abs/2611.12501)<br><sub>VinUniversity</sub> | 同传里文本如何送入 TTS 会改变完成时差。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Walrus Technical Report](https://arxiv.org/abs/2611.13689)<br><sub>Sony · 技术报告</sub> | 索尼 8B 语音音频基座，靠数据课表追上更大的 Omni。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Beyond the Transcript: Measuring and Improving the Use of Acoustic Information in Audio Language Models](https://arxiv.org/abs/2611.11573)<br><sub>UConn / UT Austin / Oxford</sub> | 用录音增益测量并修补音频语言模型是否真在听。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [ReListen: Training-Free Evidence Localization in Hour-Long Audio with Frozen Audio Language Models](https://arxiv.org/abs/2611.04480)<br><sub>CUHK-Shenzhen / Microsoft</sub> | 冻结音频语言模型扫描小时级音频，自行定位答题证据。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [WaveGen: Truly End-to-End Waveform Generation via Internal Spectral Trajectory Learning](https://arxiv.org/abs/2611.12527)<br><sub>Ajou University · NeurIPS 2026</sub> | 内部频谱轨迹学习的端到端扩散波形 TTS。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Guidance at Pure Noise Erodes Speaker Similarity in Few-Step Token-Conditioned Flow-Matching TTS](https://arxiv.org/abs/2611.11179)<br><sub>KAIST · IEEE TASLP 投稿中</sub> | 少步流匹配 TTS 在纯噪声处做 CFG 会损音色。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [PodEval: A Multimodal Evaluation Framework for Long-form Podcast Generation](https://dl.acm.org/doi/abs/10.1145/3767308.3835931)<br><sub>ACM MM 2026</sub> | 开源播客长音频生成评测，拆分文本、语音与音频维度。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [AudioCodex: Streaming Autoencoders for Live Audio](https://arxiv.org/abs/2611.12375)<br><sub>ISMIR 2026</sub> | 面向直播的严格因果、约 10 Hz 连续音频编码。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Music Inpainting With Similarity-Guided Latent Diffusion](https://arxiv.org/abs/2611.11522)<br><sub>ISMIR 2026</sub> | 相似度检索引导扩散，修补音乐大段缺失。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [REAL: Reward Modeling through Evidence-Linked Analysis of Lifelikeness in Generated Speech](https://arxiv.org/abs/2611.12406) | 用时间戳证据链监督训练语音拟真奖励模型。 | — | — | — | 暂无 |

## 副板块收录（7）

主板块在别处、兼属本板块的论文。

- 2026-12-23 · B · [LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework](https://arxiv.org/abs/2612.32383)（主板块：全双工与实时交互）
- 2026-12-19 · B · [Pine Voice 1.0: Real-Time Reasoning for Complex Tasks](https://arxiv.org/abs/2612.28768)（主板块：全双工与实时交互）
- 2026-12-16 · B · [Fish Audio Realtime1-Mini Technical Report](https://arxiv.org/abs/2612.21664)（主板块：全双工与实时交互）
- 2026-12-12 · B · [X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents](https://arxiv.org/abs/2612.14829)（主板块：全双工与实时交互）
- 2026-12-09 · B · [SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs](https://arxiv.org/abs/2612.10637)（主板块：空间音视频）
- 2026-12-09 · B · [SitCom: Scaling Egocentric Multi-Party Spoken Dialogue for Situated Communication Assistance](https://arxiv.org/abs/2612.11378)（主板块：空间音视频）
- 2026-12-02 · A · [LFM3 Technical Report](https://arxiv.org/abs/2612.00514)（主板块：Omni 全模态模型与智能体）

---

[返回目录](../README.md) · [跨期精华](../highlights.md)
