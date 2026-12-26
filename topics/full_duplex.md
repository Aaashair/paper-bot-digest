# 第 3 板块 · 全双工与实时交互

*Full-Duplex & Real-Time Interaction*

> 所有以「实时双向/全双工交互机制或流式主动交互体验」为核心卖点的工作：纯语音全双工、多/全模态全双工交互、主动式流式音视频助手、端到端实时音视频交互系统及其评测

共 4 篇 A、41 篇 B；由 `export_markdown.py` 每次运行从 `runs/issues.json` 重建，请勿手改。

## A 类（4）

- **2026-12-09** · [MIRAGE: Unlocking Proactive Video Understanding from Image Streams](https://arxiv.org/abs/2612.11602) · [第 12 期卡片](../issues/2026-12-09.md#a-2612.11602)
  - 用时刻精确的合成图流学习何时开口，并靠当前帧交叉注意力免去图像KV缓存。
  - Model/Weights / Method · 仅主页 · Kyutai Labs
  - 技术关键词：MIRAPIX · MIRAVID · cross-attention
- **2026-11-13** · [Decode Before You Hear: Speculative Listening for Chunk-Interleaved Full-Duplex Speech Language Models](https://arxiv.org/abs/2611.06982) · [第 2 期卡片](../issues/2026-11-13.md#a-2611.06982)
  - 听时用静音假设投机解码，无损加速全双工推理。
  - Method / Benchmark · 暂无 · CUHK-Shenzhen / Amphion
  - 技术关键词：Speculative Listening · self-speculative decoding · TickTock-Bench
- **2026-11-13** · [An LLM Is All You Need: Data-Efficient Adaptation to Full-Duplex, Word-Level Spoken Dialogue](https://arxiv.org/abs/2611.14774) · [第 2 期卡片](../issues/2026-11-13.md#a-2611.14774)
  - 冻住多模态LLM，约30 GPU小时做成词级全双工。
  - Method · 暂无 · AveraLabs
  - 技术关键词：thinker-talker · full-duplex · finite-state machine
- **2026-11-11** · [Confucius4-R2T2: A Stable-Prefix Streaming ASR Model for Real Real-Time Transcription](https://arxiv.org/abs/2611.06043) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.06043)
  - 用最长稳定前缀把全上下文 ASR 变成不可回改的流式识别。
  - Method / Model/Weights · 代码已开源 · NetEase Youdao
  - 技术关键词：Longest Stable Prefix · LSP · stable-prefix

## B 类（41）

| 日期 | 标题 | 核心改动 | 类型 | 方法族 | 副板块 | 代码/数据 |
| --- | --- | --- | --- | --- | --- | --- |
| [2026-12-26](../issues/2026-12-26.md) | [Imagining: Text-Only Training for Streaming Omni-Modal Interaction](https://arxiv.org/abs/2612.38500)<br><sub>The Chinese University of Hong Kong / Alibaba Token Hub</sub> | 纯文本逐秒描述微调语言模块，学会流式沉默与回复 | Method / System/Code | 架构与流式 / 数据与评测 | Omni 全模态模型与智能体 | [代码已开源](https://github.com/HarlandZZC/Imagining) |
| [2026-12-26](../issues/2026-12-26.md) | [Tango-Realtime: Adapting Turn-Based Models to Full-Duplex Streaming Interaction](https://arxiv.org/abs/2612.40543) | 共享参数双分支，把轮次骨干改成全双工流式交互 | Method / Model/Weights | 架构与流式 / 数据与评测 | Omni 全模态模型与智能体 | [仅主页](https://tango.today.ai/) |
| [2026-12-26](../issues/2026-12-26.md) | [DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy](https://arxiv.org/abs/2612.40869) | 三阶段后训练把听说、工具和桌面控制收成一条1Hz策略 | Model/Weights / 智能体/工具调用 | 在线强化学习 / 架构与流式 | Omni 全模态模型与智能体 | [仅主页](https://duplexone.github.io) |
| [2026-12-23](../issues/2026-12-23.md) | [LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework](https://arxiv.org/abs/2612.32383)<br><sub>Institute of Computing Technology, Chinese Academy of Sciences/University of Chinese Academy of Sciences</sub> | 用1秒委托和两阶段权重合并拆开话轮与工具执行 | System/Code / 智能体/工具调用 | 架构与流式 | 音频理解与生成 | [代码已开源](https://github.com/ictnlp/LiveAct) |
| [2026-12-23](../issues/2026-12-23.md) | [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)<br><sub>Nanjing University</sub> | 免训练解耦感知与执行，共享上下文先行动后验证 | System/Code / 智能体/工具调用 | 架构与流式 | Omni 全模态模型与智能体 | [代码已开源](https://github.com/MiG-NJU/MiniSkydive) |
| [2026-12-23](../issues/2026-12-23.md) | [Movens-Live: Humanoid Full-Duplex Interaction with Concurrent Speech and Whole-Body Motion](https://arxiv.org/abs/2612.33213)<br><sub>Zhejiang University/Unitree Robotics/Ant Group</sub> | 行为状态回写词表，并跨事件保留未执行动作帧。 | Method / Benchmark | 架构与流式 | — | [仅主页](https://movens-live.github.io/) |
| [2026-12-19](../issues/2026-12-19.md) | [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415)<br><sub>KAIST AI/Kakao · ICLR 2027</sub> | 固定预算下用L0门控和JET学习全双工KV淘汰 | Method | 架构与流式 | — | [代码已开源](https://github.com/jungwon-choi/DuplexKV) |
| [2026-12-19](../issues/2026-12-19.md) | [Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](https://arxiv.org/abs/2612.28911) | 用epoch门闩分开投机起草与外部写入，长任务交ACP。 | Tech Report / System/Code | 架构与流式 | Omni 全模态模型与智能体 | [代码已开源](https://github.com/kkcc-1/Alicization) |
| [2026-12-19](../issues/2026-12-19.md) | [Pine Voice 1.0: Real-Time Reasoning for Complex Tasks](https://arxiv.org/abs/2612.28768)<br><sub>Pine AI</sub> | 自适应交错推理、口语回复、工具调用与语音控制 | Tech Report / 智能体/工具调用 | 架构与流式 | 音频理解与生成 | 暂无 |
| [2026-12-16](../issues/2026-12-16.md) | [Fish Audio Automatic Turn Detection Technical Report](https://arxiv.org/abs/2612.21921)<br><sub>Fish Audio</sub> | 单次前向输出八类话轮标记并支持可撤销投机回复 | Tech Report / Model/Weights | 架构与流式 | — | [权重已开源](https://huggingface.co/fishaudio/realtime1-mini-atd) |
| [2026-12-16](../issues/2026-12-16.md) | [Bridge-Duplex: Bridging Semantic and Generative Streams for Full-Duplex Speech-to-Speech Dialogue](https://arxiv.org/abs/2612.23558)<br><sub>Korea University / Murf AI · ICLR 2027 Submission</sub> | 用桥接注意力把持久语义记忆接到全双工逐帧生成 | Method | 架构与流式 | — | [仅主页](https://anonymous77077.github.io/Bridge-Duplex_Demo/) |
| [2026-12-16](../issues/2026-12-16.md) | [Fish Audio Realtime1-Mini Technical Report](https://arxiv.org/abs/2612.21664)<br><sub>Fish Audio Team</sub> | 因果流式编码器对齐35B思考模型，并在打断通话上做结果奖励强化学习 | Tech Report / Model/Weights | 在线强化学习 / 架构与流式 | 音频理解与生成 | [仅主页](https://github.com/fishaudio/fish-realtime) |
| [2026-12-12](../issues/2026-12-12.md) | [EfficientStream: Towards Real-Time Streaming Video Understanding on Mobile Devices](https://arxiv.org/abs/2612.17232)<br><sub>Mohamed bin Zayed University of Artificial Intelligence</sub> | 每块只编码存储一次，旧KV按问回填，并学成每个事件只答一次。 | Method / System/Code | 架构与流式 | — | [代码已开源](https://github.com/ahmedheakl/EfficientStream) |
| [2026-12-12](../issues/2026-12-12.md) | [DuplexWorld-Omni: Live benchmarking of full-duplex audio-visual agents on everyday tasks](https://arxiv.org/abs/2612.14354)<br><sub>University of Maryland, College Park</sub> | 五种仿真世界中直播评测全双工视听与三阶段工具使用 | Benchmark / Dataset | 数据与评测 | Omni 全模态模型与智能体 | [代码已开源](https://github.com/duplexworld/duplexworld-benchmark) |
| [2026-12-12](../issues/2026-12-12.md) | [X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents](https://arxiv.org/abs/2612.14829)<br><sub>X-LANCE Lab / Shanghai Jiao Tong University / Shanghai Innovation Institute</sub> | 动作门控双分支并行解码对话与工具调用 | System/Code / Benchmark | 架构与流式 | 音频理解与生成 | [仅主页](https://hengtaowu.github.io/xlive) |
| [2026-12-12](../issues/2026-12-12.md) | [StreamJIT: Duplex inference for Timely Proactive Video Interaction](https://arxiv.org/abs/2612.15490)<br><sub>HKUST MMLab/Wuhan University/Peking University</sub> | 共享视觉特征上并行预生成答案，序列监督控制下发时机。 | Method / Benchmark | 架构与流式 | — | [仅主页](https://yxy0807.github.io/StreamJIT/) |
| [2026-12-09](../issues/2026-12-09.md) | [BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance](https://arxiv.org/abs/2612.07612)<br><sub>Salesforce AI Research</sub> | 把何时开口拆成 Jev 三动作控制器，整段 RL 只更新控制器。 | Method / Model/Weights | 在线强化学习 / 架构与流式 | — | [仅主页](https://github.com/SalesforceAIResearch/BLIPLiveJev) |
| [2026-12-09](../issues/2026-12-09.md) | [Beyond Voice Activity: Robust Turn-Taking Prediction for Full-Duplex Speech Interaction with Real User Conversations](https://arxiv.org/abs/2612.10891)<br><sub>Shanghai Jiao Tong University / Ant Group</sub> | 三路错开ASR加续说头，按160ms预测话轮并自适应等待 | Method | 架构与流式 | — | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [Known in Latent, Lost in Decoding: The Representation--Execution Gap in Full-Duplex Speech](https://arxiv.org/abs/2612.07578)<br><sub>Tencent / CityU / PKU</sub> | 用冻结隐状态双向门控修补全双工话轮执行 | Method | 架构与流式 | — | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation](https://arxiv.org/abs/2612.11333)<br><sub>Tongji University / Tencent Youtu Lab</sub> | 用同一模型的多步代理做教师，把取证和开口决策蒸馏进端到端权重 | Method / Model/Weights | 在线蒸馏 | — | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [LiveCPR: A Benchmark and a Runtime Verifier for Time-Critical Proactive Mistake Correction](https://arxiv.org/abs/2612.10144)<br><sub>Karlsruhe Institute of Technology / KTH Royal Institute of Technology / Durham University</sub> | 评分表编译为时序逻辑，在线决定CPR纠错何时开口。 | Benchmark / System/Code | 数据与评测 | — | [未检测](https://github.com/Kratos-Wen/LiveCPR) |
| [2026-12-05](../issues/2026-12-05.md) | [TurnBench (v1) Can Be Solved Without Predicting Turn-Taking: Lessons for Turn-Taking Benchmarks](https://arxiv.org/abs/2612.05869)<br><sub>KTH Royal Institute of Technology</sub> | 证明v1话轮评分可被活动规则事后打满，并改为固定决策点协议。 | Benchmark / Method | 数据与评测 | — | [未检测](https://github.com/gabriel-skantze/turnbench-shortcuts) |
| [2026-12-05](../issues/2026-12-05.md) | [Why Full-Duplex Speech Models Collapse in Long Conversations](https://arxiv.org/abs/2610.32349)<br><sub>Integrated Vision and Language Lab, KAIST / Kyung Hee University · ICLR 2027 Conference Submission</sub> | 钉住首个KV并惩罚复读，压低全双工长对话崩塌 | Benchmark / Method | 架构与流式 / 数据与评测 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [Proact-VL2: Reinforcement Learning for Open-Ended Proactive Real-Time Streaming Interaction](https://arxiv.org/abs/2612.01017)<br><sub>University of Texas at Austin / Microsoft Research / Microsoft Gaming</sub> | 轨迹级语境奖励强化学习开放式主动流式交互 | Method | 在线强化学习 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [StreamDLM: Streaming Video Understanding with Diffusion Large Language Model](https://arxiv.org/abs/2611.38688) | 首个块扩散流式视频模型，门控开口并冻结块内上下文。 | Method | 架构与流式 | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [InteractionBench: A Real-Time Interaction Benchmark for Streaming Video Systems](https://arxiv.org/abs/2610.05775)<br><sub>University of Pennsylvania / Stanford University / University of Illinois at Urbana-Champaign · ICLR 2027 Conference Submission</sub> | 新增负流与近失套件，按视频时钟同时评开口时机和沉默 | Benchmark / Dataset | 数据与评测 | — | [代码已开源](https://github.com/Espere-1119-Song/InteractionBench) |
| [2026-11-28](../issues/2026-11-28.md) | [$μ$-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents](https://arxiv.org/abs/2611.34920)<br><sub>Shanghai Jiao Tong University / Shanghai Artificial Intelligence Laboratory / Tsinghua University</sub> | 以反应式多用户仿真评测共享全双工语音联合任务成功 | Benchmark / Dataset | 数据与评测 | — | [代码已开源](https://github.com/lqh1106/mu-bench) |
| [2026-11-25](../issues/2026-11-25.md) | [BASE: A Backend-Agnostic Streaming Embodiment Layer for Full-Duplex Conversational Avatars](https://arxiv.org/abs/2611.30388)<br><sub>United Arab Emirates University</sub> | 只读输出语音驱动化身，并用DAHP缓解历史漂移 | System/Code / Method | 架构与流式 | — | 暂无 |
| [2026-11-21](../issues/2026-11-21.md) | [Duopra: From Full-Duplex Conversation to Full-Duplex Agency](https://arxiv.org/abs/2611.25773)<br><sub>Shanghai Jiao Tong University / Tencent</sub> | 全双工前端学工具调用与委派，同后端Pass@1从4.7%升至44.7% | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Constructing Dynamic Conversations with Neural Back-channel Generation and Voice-line Scheduling](https://arxiv.org/abs/2611.24086)<br><sub>University of Toronto, JALI Research · ACM SIGGRAPH MIG 2026</sub> | 独立配音经全双工调度插入重叠与反馈，合成可控双人对话 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [When Should a Voice Agent Speak? End-of-Turn Detection in Turkish](https://arxiv.org/abs/2611.25489) | 土耳其语轮次结束检测：微调TurnGPT结合时序可缩短回复延迟 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Leveraging Dual-Process Theory for Multimodal Multiparty Turn-Taking Prediction](https://arxiv.org/abs/2611.19484)<br><sub>IEEE TASLP (submitted)</sub> | 用双过程框架在连续多方对话中发现并核验话轮转换 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Latency, Speech Recognition and Turn-Taking in Voice Agents for Spanish Phone Negotiation: An Externally Measured Comparison of Pipecat, LiveKit and GPT-Live](https://arxiv.org/abs/2611.19118)<br><sub>Freight Technologies Inc. (Fr8Tech) AI Lab</sub> | 外部测量对比三种西语电话议价语音智能体的延迟与抢话 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Does the Voice Matter? Evaluating Frustration Detection on Deployed Clinical Voice-Agent Calls](https://arxiv.org/abs/2611.21001)<br><sub>Ufonia · ML4H 2026; GenAI4H workshop @ NeurIPS 2026</sub> | 部署临床语音座席的短轮次上，纯转写几乎检不出挫败。 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [Kezek: Splitting Mono Two-Person Conversations into Per-Speaker Tracks for Full-Duplex Dialogue Data](https://arxiv.org/abs/2611.16933) | 把双人单声道对话拆成对齐分轨，专供全双工数据。 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [JEV-VAD: Efficient Semantic Endpointing via Task-First Conditioning and Decoder-Prefix Pruning](https://arxiv.org/abs/2611.15362)<br><sub>Tianjin University</sub> | 无转写语义端点：任务前置、标量头与解码器前缀剪枝 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [AVCC: Audio-Visual Conversation Corpus for Turn-Taking Prediction with a Human Benchmark](https://arxiv.org/abs/2611.13957)<br><sub>KTH</sub> | 把 31 小时单机位对话做成带人类对照的轮次预测基准。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Omni-JEV: Text and Dual-Stream Speech Decisions](https://arxiv.org/abs/2611.13777)<br><sub>Merit Interactive Research Institute</sub> | 在片段终点用文本或双流语音预测全双工五类动作。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Real-Time Short-Response Selection for Spoken Dialogue Systems](https://arxiv.org/abs/2611.09057)<br><sub>The University of Osaka</sub> | 在VAP上用对比学习实时挑选预生成短回复以掩盖生成延迟。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Joi-Bench-Task: Benchmarking Task Coordination in Full-duplex Voice Agents through Interactive Simulation](https://arxiv.org/abs/2611.12118)<br><sub>Tencent</sub> | 用可干预模拟器评测语音智能体任务协调，商用系统仍失败。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Benchmarking Speaker Embedders in the Sub-Second Regime for Real-Time Voice AI Agents](https://arxiv.org/abs/2611.09516)<br><sub>AIST 2026</sub> | 亚秒预算下对比开源说话人嵌入，给出实时语音助手部署建议。 | — | — | — | 暂无 |

## 副板块收录（5）

主板块在别处、兼属本板块的论文。

- 2026-12-16 · B · [AFTER: Intrinsic Alignment Feedback for Robust and Alignment-Aware Text-to-Speech](https://arxiv.org/abs/2612.21839)（主板块：音频理解与生成）
- 2026-12-12 · B · [Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets](https://arxiv.org/abs/2612.14317)（主板块：音频理解与生成）
- 2026-12-12 · B · [Mid-Layer Speech Alignment: From 2.4-Second Closed-Form Ridge to Local Full-Duplex Tool-Using Voice Agents](https://arxiv.org/abs/2612.14970)（主板块：音频理解与生成）
- 2026-11-25 · B · [BEARING: Who Is Talking to Whom? Grounding Acoustic Direction in Vision for Online Multi-Party Conversation](https://arxiv.org/abs/2611.31735)（主板块：空间音视频）
- 2026-11-25 · B · [Speak When You See It: Proactive Task Assistants Should Wait for Evidence, Not the Clock](https://arxiv.org/abs/2611.30895)（主板块：第一人称与全景理解）

---

[返回目录](../README.md) · [跨期精华](../highlights.md)
