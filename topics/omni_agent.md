# 第 2 板块 · Omni 全模态模型与智能体

*Omni-Modal Models & Agents*

> 统一全模态基座架构、跨模态理解/生成能力及通用多模态 Agent/工具规划；以实时/全双工交互机制为首要卖点的工作不在本板块（主板块归第 3 板块，本板块可作副板块）；只收好与非常好

共 3 篇 A、28 篇 B；由 `export_markdown.py` 每次运行从 `runs/issues.json` 重建，请勿手改。

## A 类（3）

- **2026-12-02** · [LFM3 Technical Report](https://arxiv.org/abs/2612.00514) · [第 10 期卡片](../issues/2026-12-02.md#a-2612.00514)
  - 硬件在环重做端侧骨干与视听编解码，六个2B模型同骨干开源。
  - Model/Weights / Tech Report · 仅主页 · Liquid AI
  - 技术关键词：LiquidCodec · causal audio encoder · gated short convolutions
- **2026-11-21** · [WeMM-Video: Pushing the Frontiers of Open-Source Omni-Modal Video Understanding](https://arxiv.org/abs/2611.26409) · [第 6 期卡片](../issues/2026-11-21.md#a-2611.26409)
  - 腾讯开源双语全模态视频理解模型族，1.2T与120+基准称开源SOTA
  - Tech Report / Model/Weights · 代码已开源 · Tencent WeChat Vision / Tsinghua
  - 技术关键词：OPD · MrDPO · hybrid-thinking
- **2026-11-13** · [Duo: A Reciprocal World Model for Full-Duplex Interaction](https://arxiv.org/abs/2611.15131) · [第 2 期卡片](../issues/2026-11-13.md#a-2611.15131)
  - 音视频全双工世界模型，边感知边生成可打断。
  - Tech Report / Method · 代码已开源 · inclusionAI
  - 技术关键词：RWM · full-duplex · dual rollout distillation

## B 类（28）

| 日期 | 标题 | 核心改动 | 类型 | 方法族 | 副板块 | 代码/数据 |
| --- | --- | --- | --- | --- | --- | --- |
| [2026-12-16](../issues/2026-12-16.md) | [Anchor-Segment Consolidation for Token-Efficient Omni-Model Video Understanding](https://arxiv.org/abs/2612.19628)<br><sub>AAAI 2027</sub> | 编码前按锚点分段压缩全模态视听令牌 | Method | 架构与流式 | — | 未检测 |
| [2026-12-16](../issues/2026-12-16.md) | [OmniMemory: Towards Unified Omnimodal Memory for Long-Horizon Interactive Assistants](https://arxiv.org/abs/2612.17453)<br><sub>Tsinghua University / Alibaba Group / Peking University · ICLR 2027 (withdrawn)</sub> | 免训练构建可修订、可回放原片的全模态视听记忆 | Method | — | — | 未检测 |
| [2026-12-12](../issues/2026-12-12.md) | [WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](https://arxiv.org/abs/2612.15097)<br><sub>WeChat Vision/Tencent Inc.</sub> | 三阶段把全模态对齐、多教师蒸馏和闭集判别收进同一双编码器。 | Model/Weights / Tech Report | — | — | [代码已开源](https://github.com/Tencent/WeMM-Embedding) |
| [2026-12-12](../issues/2026-12-12.md) | [OmniSyntax: Code as a Unified Multimodal Representation for Agents](https://arxiv.org/abs/2612.15424)<br><sub>University of California, Los Angeles/Tsinghua University</sub> | 将各模态重建为可执行程序，供文本模型跨模态阅读与控制 | Method / Benchmark | 推理范式 | — | [仅主页](https://banyuanhao.github.io/OmniSyntax-Page/) |
| [2026-12-09](../issues/2026-12-09.md) | [ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](https://arxiv.org/abs/2612.10424)<br><sub>Zhejiang University / Westlake University / Alibaba Group</sub> | 主动调节采样与分辨率，并并行委派子智能体做长视频问答 | 智能体/工具调用 / Method | 在线强化学习 | — | [仅主页](https://github.com/KD-TAO/ParaOmniAgent) |
| [2026-12-09](../issues/2026-12-09.md) | [OmniDeBERTa: Replacing Modality Towers with One Efficient Encoder that Embeds, Decides and Writes across Text, Images and Speech](https://arxiv.org/abs/2612.11176)<br><sub>Knowledgator Engineering</sub> | 单塔DeBERTa加模态专家，蒸馏三塔并兼做转写 | Model/Weights / Method | 架构与流式 | — | [暂无](https://huggingface.co/collections/knowledgator/omnideberta-6b16979f305fbb0d598921eb) |
| [2026-12-05](../issues/2026-12-05.md) | [Language as a First-Class Citizen in Multimodal Representation Learning](https://arxiv.org/abs/2612.02712)<br><sub>Friedrich-Alexander-Universität Erlangen-Nürnberg</sub> | 正交拆分感知特征并在训练中优化语言共享方差，使冻结编码器可被任意未见LLM读取 | Method | — | — | 暂无 |
| [2026-12-02](../issues/2026-12-02.md) | [UniAVC: Unified Audio-Video Creation via Progressive Training and Asymmetric Scheduling](https://arxiv.org/abs/2610.24791)<br><sub>HKUST/Huawei Research · ICLR 2027 Conference Submission</sub> | 先单模态训满再冻支路，用非对称噪声日程学跨模态桥 | Method / Model/Weights | 架构与流式 | — | [代码已开源](https://github.com/HKUST-LongGroup/uniavc-model) |
| [2026-12-02](../issues/2026-12-02.md) | [OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory](https://arxiv.org/abs/2611.41580)<br><sub>Tsinghua University / Tongyi Lab, Alibaba Group / Peng Cheng Laboratory · NeurIPS 2026 Evaluations and Datasets Track</sub> | 构建图音视频多会话长期记忆基准，并按内容诊断检索失败 | Benchmark / Dataset | 数据与评测 | — | [代码已开源](https://github.com/jshmshijh/OmniMemBench) |
| [2026-11-25](../issues/2026-11-25.md) | [StudioBench: Benchmarking Agentic Multimodal Large Language Models for Productive Audiovisual Creation](https://arxiv.org/abs/2611.28902)<br><sub>Tencent / University of Chinese Academy of Sciences / Peking University</sub> | 提出160任务的无模板音视频成片智能体基准并诊断质量闭环 | Benchmark | 数据与评测 | — | [代码已开源](https://github.com/openraiser/StudioBench) |
| [2026-11-25](../issues/2026-11-25.md) | [Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents](https://arxiv.org/abs/2611.31891)<br><sub>ICLR 2027 Conference Submission</sub> | 用24.8万证据轨迹和SEPO训练全模态视频智能体 | Method / Dataset | 在线强化学习 / 数据与评测 | — | [代码已开源](https://github.com/Open-OmniCoach/omnicoach) |
| [2026-11-21](../issues/2026-11-21.md) | [HiUni: Harmonizing Understanding and Generation in Shared Visual Space](https://arxiv.org/abs/2611.26107)<br><sub>ERNIE Team, Baidu · ICLR 2027 Conference Submission</sub> | ERNIE用共享ViT与稠密骨干把VLM扩成理解+像素扩散生成 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [The Elephant in the Question: Unified Models Picture the Concepts Behind Their Answers](https://arxiv.org/abs/2611.24793) | 用统一模型自带图像生成器可视化token隐状态，无需训练解码器。 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Understanding Cross-Modal Inconsistency through Representation Subspaces in Omni Models](https://arxiv.org/abs/2611.22619)<br><sub>Soongsil University · EACL 2027 Main</sub> | 跨模态不一致的可解码方向并不等于可干预的答案子空间。 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Out of Sight, Still in Mind: Token Compression for Omni-LLMs](https://arxiv.org/abs/2607.21179)<br><sub>CoRR 2026</sub> | 训练无关地用音频对齐与文本代理压缩全模态视觉token。 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [PACD: Provenance-Aware Consensus Decoding for Mitigating Cross-Modal Hallucinations in Omnimodal Large Language Models](https://arxiv.org/abs/2611.22456)<br><sub>Xi'an Jiaotong University; University of Toronto; Tsinghua</sub> | 无训练解码，按溯源共识仲裁全模态跨模态幻觉。 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Beyond Attribute-Centric Fairness: Modelling and Mitigating Unified Bias Representation in Omni-modal Large Language Models](https://arxiv.org/abs/2611.22889)<br><sub>University of Oxford / CUHK / University of Sydney</sub> | 提出OmniDebias，抽取跨属性跨模态共享偏见再统一抑制。 | — | — | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Can Omni-modal LLMs Understand Spoken Intentions?](https://arxiv.org/abs/2611.24706)<br><sub>Renmin University of China / WeChat Vision, Tencent · ICLR 2027 (withdrawn)</sub> | 提出O-IN-Bench，评测全模态模型对口语意图的识别与内容满足。 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [UMM-JEPA: Generative Pretraining via Masked Next-Scale Representation Prediction for Unified Multimodal Models](https://arxiv.org/abs/2611.18668)<br><sub>Tencent Youtu Lab / University of Macau · ICLR 2027 (submission)</sub> | 用感知表征逐尺度预测做统一多模态预训练 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Omni-Workspace: Benchmarking Omni-Modal AI Assistants on Multimodal Workspace Tasks](https://arxiv.org/abs/2611.19202)<br><sub>Tongyi Lab / SJTU · ACL ARR 2026 October</sub> | 音视频图文工作区智能体基准，并加记忆与状态追踪 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [CineMME: From Dialogue Grounding to Narrative Reasoning in Multimodal Video Understanding](https://arxiv.org/abs/2611.15161)<br><sub>ByteDance / CASIA · NeurIPS 2026 (Evaluations & Datasets)</sub> | 对话锚定到剧情推理的叙事视频诊断基准 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [XBot-Omni: An Omni-Modal Model for Embodied Understanding and Interaction](https://arxiv.org/abs/2611.17160) | 将Omni扩展为可流式生成语音与肢体表情的具身架构 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [UniSpark: Exploring Hybrid Attention for Multimodal Understanding and Generation](https://arxiv.org/abs/2611.16517)<br><sub>Technical Report</sub> | 9B混合注意力统一模型，同时做视觉理解与图像生成 | — | — | — | 暂无 |
| [2026-11-13](../issues/2026-11-13.md) | [HyperSkill: Training-Free Omnimodal GRPO via Hypergraph-Indexed Skill-Library Evolution](https://arxiv.org/abs/2611.15178)<br><sub>NTU · NeurIPS 2026</sub> | 冻结骨干，用超图技能库替代GRPO参数更新 | — | 推理范式 | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [dNaViT: Discrete Codes are General-Purpose Visual Representations](https://arxiv.org/abs/2611.12426)<br><sub>Meituan LongCat · 技术报告</sub> | 离散视觉 tokenizer，一套码兼顾理解、生成与编辑。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [UniWeaver: Harnessing Unified Multimodal Models for Interleaved Text-Image Generation](https://arxiv.org/abs/2611.13530)<br><sub>CUHK</sub> | 为统一多模态模型加规划与视觉校验，做交错图文生成。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [When Audio and Video Mislead: Evaluating Multimodal AI for Conversational Emotion Recognition](https://arxiv.org/abs/2611.11987)<br><sub>Dongguk University · AICompS 2026</sub> | 审计 Omni 模型：匹配的音视频有用，错配会误导。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [From Weapons to Events: Evaluating Evidential Support in Multimodal AI for Policing](https://arxiv.org/abs/2611.10245)<br><sub>University of Surrey (CVSSP)</sub> | 执法BWV上评测omni模型事件证据能否被记录支撑。 | — | — | — | 暂无 |

## 副板块收录（6）

主板块在别处、兼属本板块的论文。

- 2026-12-26 · B · [Imagining: Text-Only Training for Streaming Omni-Modal Interaction](https://arxiv.org/abs/2612.38500)（主板块：全双工与实时交互）
- 2026-12-26 · B · [Tango-Realtime: Adapting Turn-Based Models to Full-Duplex Streaming Interaction](https://arxiv.org/abs/2612.40543)（主板块：全双工与实时交互）
- 2026-12-26 · B · [DuplexOne: Real-Time Tool and Computer Use with a Single Full-Duplex Policy](https://arxiv.org/abs/2612.40869)（主板块：全双工与实时交互）
- 2026-12-23 · B · [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)（主板块：全双工与实时交互）
- 2026-12-19 · B · [Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech](https://arxiv.org/abs/2612.28911)（主板块：全双工与实时交互）
- 2026-12-12 · B · [DuplexWorld-Omni: Live benchmarking of full-duplex audio-visual agents on everyday tasks](https://arxiv.org/abs/2612.14354)（主板块：全双工与实时交互）

---

[返回目录](../README.md) · [跨期精华](../highlights.md)
