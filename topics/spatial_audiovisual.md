# 第 1 板块 · 空间音视频

*Spatial Audio & Audio-Visual Understanding*

> 重点聚焦空间理解，Audio-only 与 Audio-Visual 双线并重；与板块 2–5 同一标准（只收好与非常好），无保护名额

共 3 篇 A、24 篇 B；由 `export_markdown.py` 每次运行从 `runs/issues.json` 重建，请勿手改。

## A 类（3）

- **2026-12-16** · [Distance-Selective Auditory Augmentation on Wireless Hearables](https://arxiv.org/abs/2612.22680) · [第 14 期卡片](../issues/2026-12-16.md#a-2612.22680)
  - 用对侧陈旧音频在无线助听器上做实时距离选择性增强
  - System/Code / Method · 暂无
  - 技术关键词：distance-based auditory augmentation · microphone array · spatial cues
- **2026-11-13** · [MESH: Multi-receiver Evaluation of Spatial Hearing across Egocentric and Allocentric Views](https://arxiv.org/abs/2611.16787) · [第 2 期卡片](../issues/2026-11-13.md#a-2611.16787)
  - 开源近4万题MESH，评测多接收器自他心空间听觉，现有模型远未过关。
  - Benchmark / Dataset · 代码已开源
  - 技术关键词：spatial hearing · egocentric · allocentric
- **2026-11-11** · [AudioSphere: Towards Self-Supervised Spatial Audio Representation Models](https://arxiv.org/abs/2611.09275) · [第 1 期卡片](../issues/2026-11-11.md#a-2611.09275)
  - Ambisonics掩码自编码学空间表征，并发布冻结SELD评测。
  - Method / Benchmark · 代码已开源 · Donders Institute, Radboud University
  - 技术关键词：masked autoencoder · SELD · Ambisonics

## B 类（24）

| 日期 | 标题 | 核心改动 | 类型 | 方法族 | 副板块 | 代码/数据 |
| --- | --- | --- | --- | --- | --- | --- |
| [2026-12-26](../issues/2026-12-26.md) | [Learning Embodied Spatial Hearing in Physically Faithful Acoustic Worlds](https://arxiv.org/abs/2612.38003)<br><sub>Shanghai University / Xi’an Jiaotong-Liverpool University / University of Illinois Urbana-Champaign</sub> | 用空间基与门口耦合加速波动仿真，并训练FOA全模态听觉模型 | System/Code / Benchmark | 数据与评测 | — | [仅主页](https://physhear.github.io) |
| [2026-12-23](../issues/2026-12-23.md) | [OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild](https://arxiv.org/abs/2612.35372)<br><sub>Visual Geometry Group, University of Oxford / School of Artificial Intelligence (SAI), Shanghai Jiao Tong University</sub> | 全帧同步预训练加查询解码，联合预测说话人位置与说话状态 | Method / Benchmark | 数据与评测 | — | [仅主页](https://www.robots.ox.ac.uk/~vgg/research/OmniSpeak/) |
| [2026-12-23](../issues/2026-12-23.md) | [D2AVN: Efficient Direction-Decoupled Audio-Visual Navigation in Multi-Source and Reverberant Soundscapes](https://arxiv.org/abs/2612.30171)<br><sub>EmPACT Lab / Nanyang Technological University · ICLR 2027</sub> | 解耦目标声到达与导航方向，并用深度和历史改写偏好。 | Method | 在线强化学习 | — | 暂无 |
| [2026-12-16](../issues/2026-12-16.md) | [Embedding Propagation Physics in Neural Operators for Multi-Source Sound Localization Across Microphone Arrays](https://arxiv.org/abs/2612.20261)<br><sub>Shandong University of Science and Technology / Henan University of Technology / Texas Tech University</sub> | 无参数导向核嵌入神经算子，一个模型跨阵列做多源测向。 | Method | 架构与流式 | — | [代码已开源](https://github.com/ShuoZHANG-BOT/GKNO) |
| [2026-12-16](../issues/2026-12-16.md) | [SpaceSlot: Source-Aware Perception and Language Reasoning for Dynamic Binaural Scenes](https://arxiv.org/abs/2612.22501) | 用竞争时隙对齐双耳声源，并联合隐特征与显式预测做空间问答 | Dataset / Method | 架构与流式 / 数据与评测 | — | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [Target-Conditioned Spatial Audio Reasoning in Multi-Event Scenes](https://arxiv.org/abs/2612.14905)<br><sub>University of Surrey; Guangxi University</sub> | 为音频语言模型增加可按事件切换的双耳空间证据 | Benchmark / Method | 数据与评测 | — | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [SoundingBoxes: What, When, and Where Sounds Occur in Videos](https://arxiv.org/abs/2612.17343)<br><sub>Adobe Research/Georgia Institute of Technology</sub> | 用四级级联标注蒸馏出联合预测声事件内容、时间与画面位置的模型 | Method / Benchmark | 数据与评测 | — | [仅主页](https://soundingboxes.github.io/) |
| [2026-12-12](../issues/2026-12-12.md) | [Learning Acoustic Scene Decomposition](https://arxiv.org/abs/2612.17263)<br><sub>University of Pennsylvania · ICLR 2027 (desk rejected)</sub> | 用重渲染误差梯度引导采样，联合恢复多源干声与RIR | Method | — | — | 暂无 |
| [2026-12-12](../issues/2026-12-12.md) | [Loom: Leveraging In-situ Smart Speakers for Scalable Neural Floorplan Inference](https://arxiv.org/abs/2612.14390)<br><sub>The University of Hong Kong</sub> | 固定音箱加手机多视角声学，物理引导扩散反推平面图 | Method / System/Code | — | — | [代码已开源](https://github.com/aiot-lab/ArTrace) |
| [2026-12-09](../issues/2026-12-09.md) | [Conversation FM: Tuning into Any Conversation in Acoustic Spaces](https://arxiv.org/abs/2612.12241)<br><sub>University of Washington/Zhejiang University/General Motors</sub> | 单阵列按座位分离，再用小模型收成对话频道。 | System/Code | — | — | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs](https://arxiv.org/abs/2612.10637)<br><sub>Seoul National University/University of Seoul · ICLR 2027 Conference Submission</sub> | 把FOA空间测量外置为工具，由单声道模型自适应选时间窗 | Method / 智能体/工具调用 | 在线强化学习 / 推理范式 | 音频理解与生成 | 暂无 |
| [2026-12-09](../issues/2026-12-09.md) | [SitCom: Scaling Egocentric Multi-Party Spoken Dialogue for Situated Communication Assistance](https://arxiv.org/abs/2612.11378)<br><sub>Seoul National University/KAIST/NVIDIA · NeurIPS 2026</sub> | 用头躯指向性仿真扩到1.58万小时自我中心多方对话，并建即时问答基准 | Dataset / Benchmark | 数据与评测 | 音频理解与生成 | [仅主页](https://hs-yn.github.io/SitCom) |
| [2026-12-05](../issues/2026-12-05.md) | [BL3SS: Binaural Localization Beyond Geometric Limitations and Room Reverberation](https://arxiv.org/abs/2612.03887)<br><sub>Korea Advanced Institute of Science and Technology · AAAI 2027</sub> | 单耳谱编码配合耳间交叉注意力，并用物体槽同时定位多至三个声源。 | Method | — | — | 暂无 |
| [2026-12-05](../issues/2026-12-05.md) | [NativeFOA: Representation, Editing, and Benchmarking for Spatial Audio](https://arxiv.org/abs/2612.03408)<br><sub>The Chinese University of Hong Kong/ByteDance/University of California San Diego</sub> | 用求和差分目标学习FOA表征，并以条件流匹配完成移动、删除与替换 | Method / Benchmark | 数据与评测 | — | [仅主页](https://nativefoa.github.io/) |
| [2026-12-02](../issues/2026-12-02.md) | [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](https://arxiv.org/abs/2611.37579)<br><sub>Meta Superintelligence Labs / Hebrew University of Jerusalem / New York University</sub> | 单ViT用ProtoLoss在共享时间轴上预测视听原型，并据此做世界模型规划。 | Method / Benchmark | 架构与流式 / 数据与评测 | — | [代码已开源](https://github.com/facebookresearch/jep-av) |
| [2026-12-02](../issues/2026-12-02.md) | [AcousticAgent: A Floorplan-Centric Simulation Platform for Distributed Multi-Room Speech Processing](https://arxiv.org/abs/2610.22936)<br><sub>Shanghai University; Xi'an Jiaotong-Liverpool University</sub> | 户型图驱动可编辑多房间场景并生成多通道RIR | Dataset / System/Code | 数据与评测 | — | 暂无 |
| [2026-11-25](../issues/2026-11-25.md) | [BEARING: Who Is Talking to Whom? Grounding Acoustic Direction in Vision for Online Multi-Party Conversation](https://arxiv.org/abs/2611.31735)<br><sub>University of Denver</sub> | 免标注配准阵列方位到画面，在线判别谁对谁说。 | Method / System/Code | 在线强化学习 / 离线对齐 | 全双工与实时交互 | 暂无 |
| [2026-11-25](../issues/2026-11-25.md) | [From Spatial Perception to Speech Recovery: Binaural Semantic Adaptation for Spatially Grounded Multi-Talker Transcription](https://arxiv.org/abs/2611.29012)<br><sub>Xi'an Jiaotong-Liverpool University; University of Liverpool</sub> | 冻结骨干，用双耳共享编码和耳间差分补齐空间转写 | Method / Benchmark | 数据与评测 | — | 暂无 |
| [2026-11-19](../issues/2026-11-19.md) | [Insight into Parametric First-Order Ambisonics Upscaling in Time and Frequency Domains](https://arxiv.org/abs/2611.23089)<br><sub>Ben-Gurion University</sub> | 按能量选早反射做FOA升阶，时频域更优 | — | — | — | 暂无 |
| [2026-11-17](../issues/2026-11-17.md) | [Learning Spatially Aware Audio-Visual Features from Videos with Mono Audio](https://arxiv.org/abs/2611.19593)<br><sub>Georgia Tech / Dolby · WACV 2027</sub> | 单声道视频渲染伪双耳，学习可泛化的空间视听表征。 | — | — | — | 暂无 |
| [2026-11-15](../issues/2026-11-15.md) | [Any Channel Count, One Token Stream: Incorporating Spatial Audio Understanding and Reasoning into Large Audio-Language Models](https://arxiv.org/abs/2611.18112)<br><sub>Alibaba Group / Zhejiang University · ICLR 2027 (withdrawn)</sub> | 任意通道空间LALM：交织空间token，并发布SpheraQA | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [Discrete Coding and Masked Modeling for Text-to-Stereo Audio Generation](https://dl.acm.org/doi/abs/10.1145/3767308.3835212)<br><sub>ACM MM 2026</sub> | 离散立体声编码加掩码建模，做文本生成立体声。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [AURA: Auditory Spatial Intelligence via a Unified Representation from a General-Audio Encoder through Complete Alignment](https://arxiv.org/abs/2611.13687)<br><sub>Southeast University</sub> | 冻结通用音频编码并对齐，用于空间音频问答。 | — | — | — | 暂无 |
| [2026-11-11](../issues/2026-11-11.md) | [BAmbiDrop: Array-Agnostic Speech Enhancement with Zero-Shot binaural Reproduction using Multi-center Ambisonics Encoding](https://arxiv.org/abs/2611.10561)<br><sub>ICASSP 2027 (submitted)</sub> | 多中心Ambisonics掩码实现任意阵列零样本双耳增强。 | — | — | — | 暂无 |

---

[返回目录](../README.md) · [跨期精华](../highlights.md)
