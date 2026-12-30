<div align="center">
  <h1>Awesome GUI Agent</h1>
  <p>A curated collection of papers, benchmarks and resources for <b>GUI Agents</b> &amp; <b>Computer-Use Agents</b></p>
  <p><b>English</b> · <a href="README.zh-CN.md">简体中文</a></p>
  <p>
    <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  </p>
  <p>
    <a href="https://github.com/farewellIamLoser/awesome-gui-agent/stargazers"><img src="https://img.shields.io/github/stars/farewellIamLoser/awesome-gui-agent?style=flat&color=yellow" alt="Stars"></a>
    <a href="https://github.com/farewellIamLoser/awesome-gui-agent/commits/main"><img src="https://img.shields.io/github/last-commit/farewellIamLoser/awesome-gui-agent?style=flat" alt="Last commit"></a>
    <a href="https://github.com/farewellIamLoser/awesome-gui-agent/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat" alt="PRs welcome"></a>
    <img src="https://img.shields.io/badge/papers-821-blue?style=flat" alt="Papers">
  </p>
</div>

> A curated, regularly updated list of papers, code and benchmarks on **GUI agents**: (multimodal) LLM-based agents that perceive screens and operate **web, mobile and desktop** interfaces like humans do. It covers
> - Native GUI agent models and GUI grounding
> - Agent frameworks (prompting, multi-agent, memory) for Web / Mobile / Desktop
> - Reinforcement learning, data synthesis and world models for GUI agents
> - Benchmarks, datasets, and safety & security of computer-use agents
> - Backdoor attacks & defenses for GUI agents, LLM agents and VLMs
>
> 📌 An inline tag after a title, e.g. `Mobile`, marks the main platform. A grey badge, e.g. <sub>![ScreenSpot](https://img.shields.io/badge/ScreenSpot-grey)</sub>, names the dataset/benchmark that paper introduces. A plain **Code** without a link means the code has not been released (or we have not found it). **Project** links a project page, **Data** a dataset release.
>
> 🗓️ For papers added in the 2026 update, the venue follows the authors' arXiv comment (checked 2026-11-28); work without an accepted venue is listed as arXiv, and workshop papers are listed as arXiv. Papers added in the 2026.12 new-venue update come directly from the official proceedings or accepted-paper lists (checked 2026-12-02).
>
> 🔄 Updated regularly. Missing a paper? Open an issue or PR (see [CONTRIBUTING.md](CONTRIBUTING.md)).


<details>
<summary><strong>:loudspeaker: Latest Updates</strong></summary>

- 2026.12 · **New-venue update** (+182 papers): 133 GUI-agent and 49 backdoor papers from the official proceedings / accepted-paper lists of NeurIPS 2026, ICML 2026, ECCV 2026, COLM 2026, ACL 2026, EMNLP 2026, IJCAI 2026, USENIX Security 2026 and WACV 2027
- 2026.11 · Code / project links added for 54 more papers (from arXiv author comments and Hugging Face paper pages, each link checked)
- 2026.11 · Added a Simplified Chinese version: [README.zh-CN.md](README.zh-CN.md)
- 2026.11 · Added a Mermaid **mind map** to every category (surveys, models, grounding, frameworks, world models, RL, data, safety, backdoors and benchmarks)
- 2026.11 · **2026 update** (+260 papers): 2026 work added to every GUI-agent topic (surveys, native models, grounding, frameworks, world models, RL, data & environments, safety and all benchmark tracks), covering ICLR / CVPR / ICML / ACL / ECCV / NeurIPS / EMNLP 2026 and 2026 arXiv preprints. World Models, Data and Safety now have year blocks
- 2026.11 · New section **Backdoor Attacks & Defenses** (214 papers): GUI-agent backdoors, data-free implantation, label-only poisoning, state-triggered backdoors, detection & benchmarks, plus embodied/VLA, LVLM and CLIP backdoors
- 2026.11 · Initial release: 164 papers covering surveys, models, grounding, frameworks, RL, data, world models, benchmarks and safety (up to ICLR 2026, AAAI 2026, CVPR 2026, ACL 2026)
</details>


--------------------------------------------------------------------------------------

<!--TOC-->

## 📋 Table of Contents
- [Recent Featured Papers](#-recent-featured-papers)
- [Survey Papers](#survey-papers)
- **Models**
  - [Native GUI Agent Models](#native-models)
  - [GUI Grounding & Screen Understanding](#gui-grounding)
- **Agent Systems**
  - [Agent Frameworks (Prompting / Multi-agent / Memory)](#agent-frameworks)
  - [World Models & Planning](#world-models)
- **Training**
  - [Reinforcement Learning & Self-Evolution](#reinforcement-learning)
  - [Data & Trajectory Synthesis](#data-synthesis)
- [Safety & Security](#safety)
- **Backdoor Attacks & Defenses**
  - [GUI / Mobile / Computer-Use Agents](#bd-gui)
  - [General LLM Agents & VLMs](#bd-agent)
  - [Implantation without Training Data](#bd-nodata)
  - [Clean-Input, Label-Only Poisoning](#bd-label)
  - [Triggers Beyond the Input](#bd-state)
  - [Detection, Defense & Benchmarks](#bd-defense)
  - [Embodied & VLA Agents](#bd-embodied)
  - [Large Vision-Language Models](#bd-lvlm)
  - [Vision-Language Pre-training (CLIP)](#bd-clip)
- **Benchmarks & Datasets**
  - [Web](#bench-web)
  - [Mobile](#bench-mobile)
  - [Desktop / OS](#bench-desktop)
  - [Cross-platform](#bench-cross)
  - [GUI Grounding & Understanding](#bench-grounding)
- [Open-source Projects](#projects)
- [Commercial Systems](#products)
- [Related Awesome Lists](#reference)


--------------------------------------------------------------------------------------


## 🔥 Recent Featured Papers
<!-- Venue chip colours: NeurIPS bf3989 · ICML 8250df · ICLR 1f6feb · CVPR d1242f · ICCV e16f24 · ECCV a40e26 · ACL b8860b · AAAI 6e40c9 · TMLR 0e8a6b · COLM 1b7f8c · ACMMM c2410c -->

| **Venue** | **Paper** | **Links** |
| :------: | :----------------------------------------------------------- | :------: |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks** `OSWorld 2.0` <br><sub>Mengqi Yuan, Zilong Zhou, Xinzhuang Xiong, Weiming Wu, Jiayang Sun, Jiamin Song, et al.</sub> | [Paper](https://arxiv.org/abs/2606.29537) · [Code](https://github.com/xlang-ai/OSWorld-V2) |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **Qwen-CUA: Native Computer Use for (almost) Everything** `Qwen-CUA` <br><sub>Dunjie Lu, Shuai Bai, Tianyi Bai, Sicheng Fan, Chang Gao, Jian Guan, et al.</sub> | [Paper](https://arxiv.org/abs/2608.02352) · Code |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents** `GUI-Owl-1.5` <br><sub>Haiyang Xu, Xi Zhang, Haowei Liu, Junyang Wang, Zhaozai Zhu, Shengjie Zhou, et al.</sub> | [Paper](https://arxiv.org/abs/2602.16855) · [Code](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-v3.5) |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **UI-Venus-2 Technical Report** `UI-Venus-2` <br><sub>Venus Team, Zhuohan Cai, Haoxing Chen, Jiaxuan Chen, Weizhi Chen, Changlong Gao, et al.</sub> | [Paper](https://arxiv.org/abs/2609.00028) · [Project](https://ui-venus.github.io/UI-Venus-2/) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **Grounding Computer Use Agents on Human Demonstrations** `GroundCUA` <br><sub>Aarash Feizi, Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Kaixin Li, Rabiul Awal, et al.</sub> | [Paper](https://arxiv.org/abs/2511.07332) · [Code](https://github.com/ServiceNow/GroundCUA) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments** `RedTeamCUA` <br><sub>Zeyi Liao, Jaylen Jones, Linxi Jiang, Yuting Ning, Eric Fosler-Lussier, Yu Su, et al.</sub> | [Paper](https://arxiv.org/abs/2505.21936) · [Code](https://github.com/OSU-NLP-Group/RedTeamCUA) |
| ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) | **UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning** `UI-TARS-2` <br><sub>Haoming Wang, Haoyang Zou, Huatong Song, Jiazhan Feng, Junjie Fang, Junting Lu, et al.</sub> | [Paper](https://arxiv.org/abs/2509.02544) · [Code](https://github.com/bytedance/UI-TARS) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **OpenCUA: Open Foundations for Computer-Use Agents** `OpenCUA` <br><sub>Xinyuan Wang, Bowen Wang, Dunjie Lu, Junlin Yang, Tianbao Xie, Junli Wang, et al.</sub> | [Paper](https://arxiv.org/abs/2508.09123) · [Code](https://github.com/xlang-ai/OpenCUA) |
| ![TMLR 2026](https://img.shields.io/badge/TMLR-2026-0e8a6b?style=flat-square) | **Scaling Agents for Computer Use** `Agent S3` <br><sub>Gonzalo Gonzalez-Pumariega, Vincent Tu, Chih-Lun Lee, Jiachen Yang, Ang Li, Xin Eric Wang</sub> | [Paper](https://arxiv.org/abs/2510.02250) · [Code](https://github.com/simular-ai/Agent-S) |
| ![CVPR 2026](https://img.shields.io/badge/CVPR-2026-d1242f?style=flat-square) | **UI-AGILE: Advancing GUI Agents with Effective Reinforcement Learning and Precise Inference-Time Grounding** `UI-AGILE` <br><sub>Shuquan Lian, Yuhang Wu, Jia Ma, Yifan Ding, Zihan Song, Bingqi Chen, et al.</sub> | [Paper](https://arxiv.org/abs/2507.22025) · [Code](https://github.com/KDEGroup/UI-AGILE) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **CoAct-1: Computer-using Multi-Agent System with Coding Actions** `CoAct-1` <br><sub>Linxin Song, Yutong Dai, Viraj Prabhu, Jieyu Zhang, Taiwei Shi, Li Li, et al.</sub> | [Paper](https://arxiv.org/abs/2508.03923) · Code |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows** `ScienceBoard` <br><sub>Qiushi Sun, Zhoumianze Liu, Chang Ma, Zichen Ding, Fangzhi Xu, Zhangyue Yin, et al.</sub> | [Paper](https://arxiv.org/abs/2505.19897) · [Code](https://github.com/OS-Copilot/ScienceBoard) |
| ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) | **Mobile-Agent-v3: Fundamental Agents for GUI Automation** `GUI-Owl` <br><sub>Jiabo Ye, Xi Zhang, Haiyang Xu, Haowei Liu, Junyang Wang, Zhaoqing Zhu, et al.</sub> | [Paper](https://arxiv.org/abs/2508.15144) · [Code](https://github.com/X-PLUG/MobileAgent) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **Scaling Computer-Use Grounding via User Interface Decomposition and Synthesis** `Jedi` <br><sub>Tianbao Xie, Jiaqi Deng, Xiaochuan Li, Junlin Yang, Haoyuan Wu, Jixuan Chen, et al.</sub> | [Paper](https://arxiv.org/abs/2505.13227) · [Code](https://github.com/xlang-ai/OSWorld-G) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents** `GUI-Actor` <br><sub>Qianhui Wu, Kanzhi Cheng, Rui Yang, Chaoyun Zhang, Jianwei Yang, Huiqiang Jiang, et al.</sub> | [Paper](https://arxiv.org/abs/2506.03143) · [Code](https://github.com/microsoft/GUI-Actor) |
| ![ACM MM 2025](https://img.shields.io/badge/ACM_MM-2025-c2410c?style=flat-square) | **ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use** `ScreenSpot-Pro` <br><sub>Kaixin Li, Ziyang Meng, Hongzhan Lin, Ziyang Luo, Yuchen Tian, Jing Ma, et al.</sub> | [Paper](https://arxiv.org/abs/2504.07981) · [Code](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) |


--------------------------------------------------------------------------------------


<details open>
<summary><h2 id="survey-papers">📚 Survey Papers</h2></summary>

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((GUI Agent Surveys))
    General GUI & OS Agents
      OS Agents
      GUI Agents: A Survey
      LLM-Brained GUI Agents
      Agents for Computer Use
      MLLM-based GUI Agents
      GUI Agents with Foundation Models
    Mobile & Personal Agents
      Multimodal Mobile Agents
      Personal LLM Agents
      Darwin Mobile Agent
    Training & Self-Evolution
      Reinforcement Learning in GUI Agents
      Self-Evolving Multimodal Agents
    Trust, Efficiency & Engineering
      Trustworthy GUI Agents
      Efficient GUI Agents
      Software Engineering for GUI Agents
    World Models
      Agentic World Modeling
      Text World Models
    Beyond the Screen
      Multimodal Agentic Frameworks
      Computer-Use to Robot-Use
```

| **Year** | **Pub.** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| 2026 | JAIR | A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions <br> <sup><sub>*Pascal J. Sager, Benjamin Meyer, Peng Yan, Rebekka von Wartburg-Kottler, Layan Etaiwi, Aref Enayati, Gabriel Nobel, Ahmed Abdulkadir, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2501.16150) |
| 2026 | TMLR | A Survey on Foundations and Frontiers of Multimodal Agentic Frameworks: Techniques and Applications <br> <sup><sub>*Neel Mokaria, Rishie Raj, Dheeraj Baiju, Xiaoqian Shen, Shraman Pramanick, Kevin Qinghong Lin, Arda Senocak, Mike Zheng Shou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.20379) |
| 2026 | TMLR | Reinforcement Learning in GUI Agents: A Survey Toward Digital Inhabitants <br> <sup><sub>*Junan Hu, Jian Liu, Jingxiang Lai, Jiarui Hu, Yiwei Sheng, Shuang Chen, Jian Li, Dazhao Du, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.27955)\|[Res.](https://github.com/Steve2457/Awesome-RL-GUI-Agents) |
| 2026 | arXiv | A Cross-Scenario Survey and Analysis of Self-Evolving Multimodal Agents <br> <sup><sub>*Jingjing Jiang*</sub></sup> | [Paper](https://arxiv.org/abs/2611.14256)\|[Res.](https://github.com/jingjing12110/SE-MMAgents) |
| 2026 | arXiv | Multimodal Embodied Agents: A Unified Capability-centric Perspective from Computer-Use to Robot-Use <br> <sup><sub>*Yanzhe Chen, Ziyi Yang, Jifeng Zhu, Qiming Huang, Ruihe An, Peiyao Xu, Hesen Yang, Runda Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.30108)\|[Res.](https://github.com/showlab/Awesome-Multimodal-Embodied-Agent) |
| 2026 | arXiv | Efficient GUI Agents: A Systems Survey of Observation, Memory, Action, and Runtime Optimization <br> <sup><sub>*Bizhe Bai, Jiakang Yuan, Hongming Wu, Xinyue Wang, Jie Ren, Siyao Chen, Yuchen Ya, Fan Bai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.02309) |
| 2026 | arXiv | Software Engineering for and with GUI Agent <br> <sup><sub>*Shengcheng Yu, Yuchen Ling, Junyang Xing, Quan Zhou, Chunrong Fang, Zhenyu Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2608.09278) |
| 2026 | arXiv | Darwin Mobile Agent: A Roadmap for Self-Evolution <br> <sup><sub>*Daniel Beechey, Derek Yuen, Jianheng Liu, Dezhao Luo, Tiantian He, Weilin Luo, Jun Wang, Kun Shao*</sub></sup> | [Paper](https://arxiv.org/abs/2606.20622) |
| 2026 | arXiv | Bridging the Agent-World Gap: Text World Models for LLM-based Agents <br> <sup><sub>*Yixia Li, Hongru Wang, Peng Lai, Zhiwen Ruan, He Zhu, Youxin Zhu, Ganlong Zhao, Minda Hu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.09032)\|[Res.](https://github.com/sustech-nlp/awesome-text-world-models) |
| 2026 | arXiv | Agentic World Modeling: Foundations, Capabilities, Laws, and Beyond <br> <sup><sub>*Meng Chu, Xuan Billy Zhang, Kevin Qinghong Lin, Lingdong Kong, Jize Zhang, Teng Tu, Weijian Ma, Ziqi Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.22748)\|[Res.](https://github.com/matrix-agent/awesome-agentic-world-modeling) |
| 2025 | ACL | OS Agents: A Survey on MLLM-based Agents for General Computing Devices Use <br> <sup><sub>*Xueyu Hu, Tao Xiong, Biao Yi, Zishu Wei, Ruixuan Xiao, Yurun Chen, Jiasheng Ye, Meiling Tao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.04482)\|[Res.](https://github.com/OS-Agent-Survey/OS-Agent-Survey) |
| 2025 | ACL Findings | GUI Agents: A Survey <br> <sup><sub>*Dang Nguyen, Jian Chen, Yu Wang, Gang Wu, Namyong Park, Zhengmian Hu, Hanjia Lyu, Junda Wu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.13501) |
| 2025 | arXiv | A Survey on (M)LLM-Based GUI Agents <br> <sup><sub>*Fei Tang, Haolei Xu, Hang Zhang, Siqi Chen, Xingyu Wu, Yongliang Shen, Wenqi Zhang, Guiyang Hou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2504.13865)\|[Res.](https://github.com/ZJU-REAL/Awesome-GUI-Agents) |
| 2025 | arXiv | Towards Trustworthy GUI Agents: A Survey <br> <sup><sub>*Yucheng Shi, Wenhao Yu, Jingyuan Huang, Wenlin Yao, Wenhu Chen, Ninghao Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2503.23434)\|[Res.](https://github.com/sycny/Awesome-Trustworthy-GUI-Agents) |
| 2024 | arXiv | Large Language Model-Brained GUI Agents: A Survey <br> <sup><sub>*Chaoyun Zhang, Shilin He, Jiaxu Qian, Bowen Li, Liqun Li, Si Qin, Yu Kang, Minghua Ma, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.18279)\|[Res.](https://github.com/vyokky/LLM-Brained-GUI-Agents-Survey) |
| 2024 | arXiv | GUI Agents with Foundation Models: A Comprehensive Survey <br> <sup><sub>*Shuai Wang, Weiwen Liu, Jingxuan Chen, Yuqi Zhou, Weinan Gan, Xingshan Zeng, Yuhan Che, Shuai Yu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.04890) |
| 2024 | arXiv | Foundations and Recent Trends in Multimodal Mobile Agents: A Survey <br> <sup><sub>*Biao Wu, Yanda Li, Zhiwei Zhang, Yunchao Wei, Meng Fang, Ling Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2411.02006)\|[Res.](https://github.com/aialt/awesome-mobile-agents) |
| 2024 | arXiv | Personal LLM Agents: Insights and Survey about the Capability, Efficiency and Security <br> <sup><sub>*Yuanchun Li, Hao Wen, Weijun Wang, Xiangyu Li, Yizhen Yuan, Guohong Liu, Jiacheng Liu, Wenxing Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2401.05459)\|[Res.](https://github.com/MobileLLM/Personal_LLM_Agents_Survey) |


</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="native-models">🤖 Native GUI Agent Models</h2></summary>

> End-to-end (M)LLMs trained to perceive screenshots and output GUI actions directly.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Native GUI Agent Models))
    Foundation Model Families
      UI-TARS · UI-TARS-2
      GUI-Owl · GUI-Owl-1.5
      UI-Venus · UI-Venus-1.5 · UI-Venus-2
      Qwen-CUA · Qwen-UI-Agent
      CogAgent · AutoGLM
    Open Recipes & Stacks
      OpenCUA
      ScaleCUA
      OpenGCUA
      OpenMobile-2
      Aguvis
    Desktop Computer Use
      EvoCUA · EvoCUA-1.5
      NorthCUA
      OS-Helix
      Mage-VL-Cowork
    Mobile & On-device
      BlueLM-GUI
      Xiaomi-GUI-0
      PhoneBuddy
      X-OmniClaw
      LiMAC
    Web Agents
      MolmoWeb
      Fara-1.5
      Holo1
      WebGUM · AutoWebGLM
    Unified & New Architectures
      ShowUI
      Magma · UI + Robotics
      NaviMaster · GUI + Embodied
      LLaDA-UI · Diffusion
      UI-MOPD · MintAct
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`ToolCUA`</sup> | ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents `Desktop` <br> <sup><sub>*XuHao Hu, Xi Zhang, Haiyang Xu, Kyle Qiao, Jingyi Yang, Xuanjing Huang, Jing Shao, Ming Yan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.12481)\|[Code](https://github.com/X-PLUG/ToolCUA) |
| ICML<br><sup>2026</sup> | <sup>`HyperTrack`</sup> | Scaling, Benchmarking, and Reasoning of Vision-Language Agents for Mobile GUI Navigation `Mobile` <sub>![HyperTrack](https://img.shields.io/badge/HyperTrack-grey)</sub> <br> <sup><sub>*Heng Qu, Yike Liu, Renren Jin, Wenzong Zhang, Pengzhi Gao, Wei Liu, Jian Luan*</sub></sup> | [Paper](https://arxiv.org/abs/2605.27134)\|Code |
| ACL<br><sup>2026</sup> | <sup>`NaviMaster`</sup> | NaviMaster: Learning a Unified Policy for GUI and Embodied Navigation Tasks `GUI+Embodied` <br> <sup><sub>*Zhihao Luo, Wentao Yan, Jingyu Gong, Min Wang, Zhizhong Zhang, Xuhong Wang, Yuan Xie, Xin Tan*</sub></sup> | [Paper](https://arxiv.org/abs/2508.02046)\|[Project](https://iron-boyy.github.io/navimaster-page/) |
| ACL<br><sup>2026</sup> | <sup>`GUI0`</sup> | GUI0: Self-Evolving Foundational GUI Agents in Super App Ecosystems `Mobile` <br> <sup><sub>*Xinyi Wang, Wei Dai, Kyle Qiao, Ke Wang, Peng Chen, Gang Cao, Kang Qin, Zhongpu Wang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.2052/)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`SecAgent`</sup> | SecAgent: Efficient Mobile GUI Agent with Semantic Context `Mobile` <br> <sup><sub>*Yiping Xie, Chensong, Jingxuan Xing, Wei Jiang, Zekun Zhu, Yingyao Wang, Pi Bu, Jun Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.08533)\|[Data](https://huggingface.co/datasets/alibabagroup/CMGUI) |
| ACL Findings<br><sup>2026</sup> | <sup>`OpenPhone`</sup> | OpenPhone: Mobile Agentic Foundation Models `Mobile` <br> <sup><sub>*Yangqin Jiang, Chao Huang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1518/)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`MaP`</sup> | Towards Omni-dimensional GUI Agent Navigation with Masked Trajectory Prediction <br> <sup><sub>*Yan Zhang, Pei Fu, Daiqing Wu, Huawen Shen, Ruoceng Zhang, Shaojie Zhang, Jiahui Yang, Yu Zhou, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.327/)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`TickCUA`</sup> | TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters `Web` <sub>![TickCUA Boards](https://img.shields.io/badge/TickCUA_Boards-grey)</sub> <br> <sup><sub>*Sungguk Cha*</sub></sup> | [Paper](https://arxiv.org/abs/2612.44286)\|[Code](https://huggingface.co/sungguk/TickCUA-0.2M) |
| arXiv<br><sup>2026</sup> | <sup>`NorthCUA`</sup> | NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale `Desktop` <br> <sup><sub>*Chaoyun Zhang, Bingxuan Li, Pinxue Guo, Yangfan Gao, Zikun Cai, Tianci Xie, Hui Li, Yuqi Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2611.02102)\|[Code](https://github.com/beipo-ai/NorthCUA) |
| arXiv<br><sup>2026</sup> | <sup>`Mage-VL-Cowork`</sup> | Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses `Desktop` <br> <sup><sub>*Xiaoyi Zhang, Haoqing Wang, Xinjie Zhang, Xiang Ming, Xing Wang, Senqiao Yang, Kaichen Zhang, Zhaoyang Jia, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.40747)\|[Project](https://microsoft.github.io/Mage) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Helix`</sup> | OS-Helix: Unifying GUI Interaction and Code Execution in Native Computer-Using Agents `Desktop` <br> <sup><sub>*Bowen Yang, Kaiming Jin, Zichen Ding, Zhenyu Wu, Zehao Li, Zhoumianze Liu, Kanzhi Cheng, Fangzhi Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.22234)\|[Code](https://github.com/OS-Copilot/OS-Helix) |
| arXiv<br><sup>2026</sup> | <sup>`OpenGCUA`</sup> | OpenGCUA: Toward a Fully Open Stack for Generalist Computer Use `Desktop` <br> <sup><sub>*Hanzhang Zhou, Long Li, Quyu Kong, Lei Wang, Panrong Tong, Long Chen, Tianyu Xia, Gongjie Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.22200)\|[Code](https://github.com/Tongyi-MAI/OpenGCUA) |
| arXiv<br><sup>2026</sup> | <sup>`OpenMobile-2`</sup> | OpenMobile-2: Building Versatile Mobile Agents with Scalable Environments and App-Native Tools `Mobile` <br> <sup><sub>*Chenyang Yan, Yingying Zhang, Kanzhi Cheng, Qiushi Sun, Zhengyuan Pan, Zheng Ma, Hang Yan, Yian Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.14157)\|[Code](https://github.com/OpenMobile2/OpenMobile2-Code) |
| arXiv<br><sup>2026</sup> | <sup>`MintAct`</sup> | MintAct: A Unified Visual Agent for Digital Environments `Cross-platform` <br> <sup><sub>*Mingfei Gao, Rui Tian, Haiming Gang, Bohan Zhai, Le Zhang, Yuanzheng Gong, Di Feng, Ege Özsoy, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.22083)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`LLaDA-UI`</sup> | LLaDA-UI: Bringing Block-wise Diffusion to Vision-Language GUI Agents `Cross-platform` <br> <sup><sub>*Zhangxuan Gu, Haoxing Chen, Qi Qin, Yi Xin, Kai Gan, Lin Liu, Long Cui, Xiaomei Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.13287)\|[Code](https://github.com/inclusionAI/LLaDA-UI) |
| arXiv<br><sup>2026</sup> | <sup>`BlueLM-GUI`</sup> | BlueLM-GUI Technical Report: A Real-Device-Centric Flywheel for Self-Improving Mobile GUI Agents `Mobile` <br> <sup><sub>*Tong Ye, Kunyang Han, Guozhi Wang, Longqiang Luo, Zhifeng Ding, Yongxiang Zhang, Xiaolei Shen, Yuxuan Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.12394)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Venus-2`</sup> | UI-Venus-2 Technical Report `Cross-platform` <br> <sup><sub>*Venus Team, Zhuohan Cai, Haoxing Chen, Jiaxuan Chen, Weizhi Chen, Changlong Gao, Zhangxuan Gu, Yuan Guo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.00028)\|[Project](https://ui-venus.github.io/UI-Venus-2/) |
| arXiv<br><sup>2026</sup> | <sup>`UI-Mate`</sup> | UI-Mate: Advancing Open-Weight Foundation GUI Agents with In-Context Demonstrations `Cross-platform` <br> <sup><sub>*Zihan Ding, Longxu Dou, Qi Gao, Xiangwu Guo, Shengchao Hu, Zilong Huang, Zihang Jiang, Lei Ke, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.15930)\|[Code](https://github.com/Tencent/UI-Mate) |
| arXiv<br><sup>2026</sup> | <sup>`Qwen-CUA`</sup> | Qwen-CUA: Native Computer Use for (almost) Everything `Cross-platform` <br> <sup><sub>*Dunjie Lu, Shuai Bai, Tianyi Bai, Sicheng Fan, Chang Gao, Jian Guan, Feng Hu, Mianqiu Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.02352)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`Qwen-UI-Agent`</sup> | Qwen-UI-Agent Technical Report: Toward Next-Generation Real-World Centric Foundation GUI Agents `Cross-platform` <br> <sup><sub>*Hanzhang Zhou, Panrong Tong, Xu Zhang, Quyu Kong, Chenglin Cai, Tianyu Xia, Gongjie Zhang, Jianan Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.28227)\|[Project](https://tongyi-mai.github.io/Qwen-UI-Agent/) |
| arXiv<br><sup>2026</sup> | <sup>`EvoCUA-1.5`</sup> | EvoCUA-1.5: Online Reinforcement Learning for Multi-turn Computer-Use Agents `Desktop` <br> <sup><sub>*Mianqiu Huang, Taofeng Xue, Chong Peng, Jinrui Ding, Jie Yang, Sicheng Fan, Jiale Hong, Yufei Gao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.09773)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-MOPD`</sup> | UI-MOPD: Multi-Platform On-Policy Distillation for Unified GUI Agents `Cross-platform` <br> <sup><sub>*Niu Lian, Tongbo Chen, Zhehao Yu, Chengzhen Duan, Fazhan Liu, Hui Liu, Pei Fu, Jian Luan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.04425)\|[Code](https://github.com/EliSpectre/UI-MOPD) |
| arXiv<br><sup>2026</sup> | <sup>`Xiaomi-GUI-0`</sup> | Xiaomi-GUI-0 Technical Report `Mobile` <br> <sup><sub>*Wanxia Cao, Chengzhen Duan, Pei Fu, Pengzhi Gao, Niu Lian, Fazhan Liu, Hui Liu, Heng Qu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.31410)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`PhoneBuddy`</sup> | PhoneBuddy: Training Open Models for Agentic Phone Use `Mobile` <br> <sup><sub>*Zhengyang Tang, Xin Lai, Pengyuan Lyu, Xinyuan Wang, Tianyi Bai, Chenxin Li, Yiduo Guo, Huawen Shen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.23049)\|[Code](https://github.com/PhoneBuddyAI/phonebuddy) |
| arXiv<br><sup>2026</sup> | <sup>`Fara-1.5`</sup> | Fara-1.5: Scalable Learning Environments for Computer Use Agents `Web` <br> <sup><sub>*Ahmed Awadallah, Sahil Gupta, Yash Lara, Yadong Lu, Hussein Mozannar, Akshay Nambi, Zach Nussbaum, Yash Pandya, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.20785)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`X-OmniClaw`</sup> | X-OmniClaw Technical Report: A Unified Mobile Agent for Multimodal Understanding and Interaction `Mobile` <br> <sup><sub>*Xiaoming Ren, Ru Zhen, Chao Li, Yang Song, Qiuxia Hou, Yanhao Zhang, Peng Liu, Qi Qi, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.05765)\|[Code](https://github.com/OPPO-Mente-Lab/X-OmniClaw) |
| arXiv<br><sup>2026</sup> | <sup>`MolmoWeb`</sup> | MolmoWeb: Open Visual Web Agent and Open Data for the Open Web `Web` <br> <sup><sub>*Tanmay Gupta, Piper Wolters, Zixian Ma, Peter Sushko, Rock Yuren Pang, Diego Llanes, Yue Yang, Taira Anderson, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.08516)\|[Project](https://allenai.org/blog/molmoweb) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Libra`</sup> | GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware Supervision and Partially Verifiable RL `Cross-platform` <br> <sup><sub>*Rui Yang, Qianhui Wu, Zhaoyang Wang, Hanyang Chen, Ke Yang, Hao Cheng, Huaxiu Yao, Baolin Peng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.22190)\|[Code](https://github.com/GUI-Libra/GUI-Libra) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Owl-1.5`</sup> | Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents `Cross-platform` <br> <sup><sub>*Haiyang Xu, Xi Zhang, Haowei Liu, Junyang Wang, Zhaozai Zhu, Shengjie Zhou, Xuhao Hu, Feiyu Gao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.16855)\|[Code](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-v3.5) |
| arXiv<br><sup>2026</sup> | <sup>`UI-Venus-1.5`</sup> | UI-Venus-1.5 Technical Report `Cross-platform` <br> <sup><sub>*Venus Team, Changlong Gao, Zhangxuan Gu, Yulin Liu, Xinyu Qiu, Shuheng Shen, Yue Wen, Tianyu Xia, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.09082)\|[Code](https://github.com/inclusionAI/UI-Venus) |
| arXiv<br><sup>2026</sup> | <sup>`OmegaUse`</sup> | OmegaUse: Building a General-Purpose GUI Agent for Autonomous Task Execution `Cross-platform` <br> <sup><sub>*Le Zhang, Yixiong Xiao, Xinjiang Lu, Jingjia Cao, Yusai Zhao, Jingbo Zhou, Lang An, Zikan Feng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.20380)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`EvoCUA`</sup> | EvoCUA: Evolving Computer Use Agents via Learning from Scalable Synthetic Experience `Desktop` <br> <sup><sub>*Taofeng Xue, Chong Peng, Mianqiu Huang, Linsen Guo, Tiancheng Han, Haozhe Wang, Jianing Wang, Xiaocheng Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.15876)\|[Code](https://github.com/meituan/EvoCUA) |

</details>

<details>
<summary><h3>2025</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`OpenCUA`</sup> | OpenCUA: Open Foundations for Computer-Use Agents `Desktop` <sub>![AgentNet](https://img.shields.io/badge/AgentNet-grey)</sub> <br> <sup><sub>*Xinyuan Wang, Bowen Wang, Dunjie Lu, Junlin Yang, Tianbao Xie, Junli Wang, Jiaqi Deng, Xiaole Guo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.09123)\|[Code](https://github.com/xlang-ai/OpenCUA) |
| ICML<br><sup>2025</sup> | <sup>`Aguvis`</sup> | Aguvis: Unified Pure Vision Agents for Autonomous GUI Interaction `Cross-platform` <br> <sup><sub>*Yiheng Xu, Zekun Wang, Junli Wang, Dunjie Lu, Tianbao Xie, Amrita Saha, Doyen Sahoo, Tao Yu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.04454)\|[Code](https://github.com/xlang-ai/aguvis) |
| ICLR<br><sup>2025</sup> | <sup>`LiMAC`</sup> | Lightweight Neural App Control `Mobile` <br> <sup><sub>*Filippos Christianos, Georgios Papoudakis, Thomas Coste, Jianye Hao, Jun Wang, Kun Shao*</sub></sup> | [Paper](https://arxiv.org/abs/2410.17883)\|Code |
| CVPR<br><sup>2025</sup> | <sup>`SpiritSight`</sup> | SpiritSight Agent: Advanced GUI Agent with One Look `Cross-platform` <br> <sup><sub>*Zhiyuan Huang, Ziming Cheng, Junting Pan, Zhaohui Hou, Mingjie Zhan*</sub></sup> | [Paper](https://arxiv.org/abs/2503.03196)\|[Project](https://hzhiyuan.github.io/SpiritSight-Agent) |
| CVPR<br><sup>2025</sup> | <sup>`Magma`</sup> | Magma: A Foundation Model for Multimodal AI Agents `UI+Robotics` <br> <sup><sub>*Jianwei Yang, Reuben Tan, Qianhui Wu, Ruijie Zheng, Baolin Peng, Yongyuan Liang, Yu Gu, Mu Cai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2502.13130)\|[Code](https://github.com/microsoft/Magma) |
| CVPR<br><sup>2025</sup> | <sup>`ShowUI`</sup> | ShowUI: One Vision-Language-Action Model for GUI Visual Agent `Cross-platform` <br> <sup><sub>*Kevin Qinghong Lin, Linjie Li, Difei Gao, Zhengyuan Yang, Shiwei Wu, Zechen Bai, Weixian Lei, Lijuan Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.17465)\|[Code](https://github.com/showlab/ShowUI) |
| arXiv<br><sup>2025</sup> | <sup>`ScaleCUA`</sup> | ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data `Cross-platform` <br> <sup><sub>*Zhaoyang Liu, Jingjing Xie, Zichen Ding, Zehao Li, Bowen Yang, Zhenyu Wu, Xuehui Wang, Qiushi Sun, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.15221)\|[Code](https://github.com/OpenGVLab/ScaleCUA) |
| arXiv<br><sup>2025</sup> | <sup>`UI-TARS-2`</sup> | UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning `Cross-platform` <br> <sup><sub>*Haoming Wang, Haoyang Zou, Huatong Song, Jiazhan Feng, Junjie Fang, Junting Lu, Longxiang Liu, Qinyu Luo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.02544)\|[Code](https://github.com/bytedance/UI-TARS) |
| arXiv<br><sup>2025</sup> | <sup>`GUI-Owl`</sup> | Mobile-Agent-v3: Fundamental Agents for GUI Automation `Cross-platform` <br> <sup><sub>*Jiabo Ye, Xi Zhang, Haiyang Xu, Haowei Liu, Junyang Wang, Zhaoqing Zhu, Ziwei Zheng, Feiyu Gao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.15144)\|[Code](https://github.com/X-PLUG/MobileAgent) |
| arXiv<br><sup>2025</sup> | <sup>`UI-Venus`</sup> | UI-Venus Technical Report: Building High-performance UI Agents with RFT `Mobile` <br> <sup><sub>*Zhangxuan Gu, Zhengwen Zeng, Zhenyu Xu, Xingran Zhou, Shuheng Shen, Yunfei Liu, Beitong Zhou, Changhua Meng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.10833)\|[Code](https://github.com/inclusionAI/UI-Venus) |
| arXiv<br><sup>2025</sup> | <sup>`Holo1`</sup> | Surfer-H Meets Holo1: Cost-Efficient Web Agent Powered by Open Weights `Web` <br> <sup><sub>*Mathieu Andreux, Breno Baldas Skuk, Hamza Benchekroun, Emilien Biré, Antoine Bonnet, Riaz Bordie, Nathan Bout, Matthias Brunel, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.02865)\|Code |
| arXiv<br><sup>2025</sup> | <sup>`UI-TARS`</sup> | UI-TARS: Pioneering Automated GUI Interaction with Native Agents `Cross-platform` <br> <sup><sub>*Yujia Qin, Yining Ye, Junjie Fang, Haoming Wang, Shihao Liang, Shizuo Tian, Junda Zhang, Jiahao Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2501.12326)\|[Code](https://github.com/bytedance/UI-TARS) |
| arXiv<br><sup>2025</sup> | <sup>`InfiGUIAgent`</sup> | InfiGUIAgent: A Multimodal Generalist GUI Agent with Native Reasoning and Reflection `Cross-platform` <br> <sup><sub>*Yuhang Liu, Pengxiang Li, Zishu Wei, Congkai Xie, Xueyu Hu, Xinchen Xu, Shengyu Zhang, Xiaotian Han, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2501.04575)\|[Code](https://github.com/Reallm-Labs/InfiGUIAgent) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2024</sup> | <sup>`WebAgent`</sup> | A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis `Web` <br> <sup><sub>*Izzeddin Gur, Hiroki Furuta, Austin Huang, Mustafa Safdari, Yutaka Matsuo, Douglas Eck, Aleksandra Faust*</sub></sup> | [Paper](https://arxiv.org/abs/2307.12856)\|Code |
| ICLR<br><sup>2024</sup> | <sup>`WebGUM`</sup> | Multimodal Web Navigation with Instruction-Finetuned Foundation Models `Web` <br> <sup><sub>*Hiroki Furuta, Kuang-Huei Lee, Ofir Nachum, Yutaka Matsuo, Aleksandra Faust, Shixiang Shane Gu, Izzeddin Gur*</sub></sup> | [Paper](https://arxiv.org/abs/2305.11854)\|Code |
| CVPR<br><sup>2024</sup> | <sup>`CogAgent`</sup> | CogAgent: A Visual Language Model for GUI Agents `Cross-platform` <br> <sup><sub>*Wenyi Hong, Weihan Wang, Qingsong Lv, Jiazheng Xu, Wenmeng Yu, Junhui Ji, Yan Wang, Zihan Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2312.08914)\|[Code](https://github.com/THUDM/CogAgent) |
| ACL<br><sup>2024</sup> | <sup>`CoCo-Agent`</sup> | CoCo-Agent: A Comprehensive Cognitive MLLM Agent for Smartphone GUI Automation `Mobile` <br> <sup><sub>*Xinbei Ma, Zhuosheng Zhang, Hai Zhao*</sub></sup> | [Paper](https://arxiv.org/abs/2402.11941)\|[Code](https://github.com/xbmxb/CoCo-Agent) |
| ACL Findings<br><sup>2024</sup> | <sup>`Auto-GUI`</sup> | You Only Look at Screens: Multimodal Chain-of-Action Agents `Mobile` <br> <sup><sub>*Zhuosheng Zhang, Aston Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2309.11436)\|[Code](https://github.com/cooelf/Auto-GUI) |
| KDD<br><sup>2024</sup> | <sup>`AutoWebGLM`</sup> | AutoWebGLM: A Large Language Model-based Web Navigating Agent `Web` <br> <sup><sub>*Hanyu Lai, Xiao Liu, Iat Long Iong, Shuntian Yao, Yuxuan Chen, Pengbo Shen, Hao Yu, Hanchen Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2404.03648)\|[Code](https://github.com/THUDM/AutoWebGLM) |
| arXiv<br><sup>2024</sup> | <sup>`Falcon-UI`</sup> | Falcon-UI: Understanding GUI Before Following User Instructions `Cross-platform` <br> <sup><sub>*Huawen Shen, Chang Liu, Gengluo Li, Xinlong Wang, Yu Zhou, Can Ma, Xiangyang Ji*</sub></sup> | [Paper](https://arxiv.org/abs/2412.09362)\|Code |
| arXiv<br><sup>2024</sup> | <sup>`AutoGLM`</sup> | AutoGLM: Autonomous Foundation Agents for GUIs `Web/Mobile` <br> <sup><sub>*Xiao Liu, Bo Qin, Dongzhu Liang, Guang Dong, Hanyu Lai, Hanchen Zhang, Hanlin Zhao, Iat Long Iong, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.00820)\|Code |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="gui-grounding">🎯 GUI Grounding & Screen Understanding</h2></summary>

> Locating UI elements from natural-language instructions, screen parsing and UI understanding.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((GUI Grounding))
    Grounding Models & Data
      SeeClick
      OS-Atlas
      UGround
      Aria-UI
      Jedi
      GroundCUA
    Beyond Coordinate Tokens
      GUI-Actor
      Seg2Click
      ScreenParse
      Vision-Language Diffusion Grounding
    Zoom & Visual Search
      UI-Zoomer
      InnerZoom
      GUI-Lens
      RegionFocus
      V2P · GUI-Eyes
    RL & Test-time Scaling
      GTA1
      InfiGUI-G1
      GUI-Cursor
      Propose-then-Critic
      LPO
    Reliability & Calibration
      SafeGround
      PACE
      BAMI
    Screen Parsing & Understanding
      OmniParser
      Ferret-UI · Ferret-UI 2
      ScreenAI
      Pix2Struct
      SoM
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`GUI-SD`</sup> | Learn Where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding <br> <sup><sub>*Yan Zhang, Daiqing Wu, Huawen Shen, Can Ma, Yu Zhou*</sub></sup> | [Paper](https://arxiv.org/abs/2605.00642)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`PAGER`</sup> | PAGER: Bridging the Semantic-Execution Gap in Point-Precise Geometric GUI Control <sub>![PAGE Bench](https://img.shields.io/badge/PAGE_Bench-grey)</sub> <br> <sup><sub>*Jingxuan Wei, Xi Bai, Shan Liu, Caijun Jia, Zheng Sun, Xinglong Xu, Siyuan Li, Linzhuang Sun, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.15963)\|Code |
| ICML<br><sup>2026</sup> | <sup>`ScreenParse`</sup> | ScreenParse: Moving Beyond Sparse Grounding with Complete Screen Parsing Supervision <sub>![ScreenParse](https://img.shields.io/badge/ScreenParse-grey)</sub> <br> <sup><sub>*A. Said Gurbuz, Sunghwan Hong, Ahmed Nassar, Marc Pollefeys, Peter Staar*</sub></sup> | [Paper](https://arxiv.org/abs/2602.14276)\|[Project](https://saidgurbuz.github.io/screenparse/) |
| ICML<br><sup>2026</sup> | <sup>`GUI-Cursor`</sup> | Learning GUI Grounding with Spatial Reasoning from Visual Feedback <br> <sup><sub>*Yu Zhao, Wei-Ning Chen, Huseyin Atahan Inan, Samuel Kessler, Lu Wang, Lukas Wutschitz, Fangkai Yang, Chaoyun Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.21552)\|Code |
| ICML<br><sup>2026</sup> | <sup>`Trifuse`</sup> | Trifuse: Enhancing Attention-Based GUI Grounding via Multimodal Fusion <br> <sup><sub>*Longhui Ma, Di Zhao, Siwei Wang, Zhao Lv, Miao Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2602.06351)\|Code |
| ICML<br><sup>2026</sup> | <sup>`GUI-Spotlight`</sup> | GUI-Spotlight: Adaptive Iterative Focus Refinement for Enhanced GUI Visual Grounding <br> <sup><sub>*Bin Lei, Nuo Xu, Ali Payani, Mingyi Hong, Chunhua Liao, Yu Cao, Caiwen Ding*</sub></sup> | [Paper](https://arxiv.org/abs/2510.04039)\|Code |
| ICLR<br><sup>2026</sup> | <sup>`GroundCUA`</sup> | Grounding Computer Use Agents on Human Demonstrations `Desktop` <sub>![GroundCUA](https://img.shields.io/badge/GroundCUA-grey)</sub> <br> <sup><sub>*Aarash Feizi, Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Kaixin Li, Rabiul Awal, Xing Han Lù, Johan Obando-Ceron, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2511.07332)\|[Code](https://github.com/ServiceNow/GroundCUA) |
| ICLR<br><sup>2026</sup> | <sup>`GTA1`</sup> | GTA1: GUI Test-time Scaling Agent `Cross-platform` <br> <sup><sub>*Yan Yang, Dongxu Li, Yutong Dai, Yuhao Yang, Ziyang Luo, Zirui Zhao, Zhiyuan Hu, Junzhe Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.05791)\|[Code](https://github.com/Yan98/GTA1) |
| CVPR<br><sup>2026</sup> | <sup>`BAMI`</sup> | BAMI: Training-Free Bias Mitigation in GUI Grounding <br> <sup><sub>*Borui Zhang, Bo Zhang, Bo Wang, Wenzhao Zheng, Yuhao Cheng, Liang Tang, Yiqiang Yan, Jie Zhou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.06664)\|[Code](https://github.com/Neur-IO/BAMI) |
| CVPR<br><sup>2026</sup> | <sup>`--`</sup> | Towards GUI Agents: Vision-Language Diffusion Models for GUI Grounding <br> <sup><sub>*Shrinidhi Kumbhar, Haofu Liao, Srikar Appalaraju, Kunwar Yashraj Singh*</sub></sup> | [Paper](https://arxiv.org/abs/2603.26211)\|Code |
| ECCV<br><sup>2026</sup> | <sup>`GUI-AIMA`</sup> | GUI-AIMA: Aligning Intrinsic Multimodal Attention with a Context Anchor for GUI Grounding <br> <sup><sub>*Shijie Zhou, Viet Lai, Hao Tan, Jihyung Kil, Wanrong Zhu, Changyou Chen, Ruiyi Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2511.00810)\|[Code](https://github.com/sjz5202/GUI-AIMA) |
| ECCV<br><sup>2026</sup> | <sup>`DeCoPatch`</sup> | DeCoPatch: Revealing Causal Latent Subspaces in Vision-Language Models for GUI Grounding <br> <sup><sub>*Yongkang Zhang, Linjia Kang, Zhimin Wang, Duo Wu, Zhi Wang*</sub></sup> | [Paper](https://eccv.ecva.net/virtual/2026/poster/4189)\|Code |
| ECCV<br><sup>2026</sup> | <sup>`CANL`</sup> | Learning from Reliable Negatives: Confidence-Anchored Test-Time Adaptation for GUI Grounding <br> <sup><sub>*Yizhou Liu, Fei Tang, Yuchen Yan, Zhengxi Lu, Songqin Nong, Tao Jiang, Wenhao Xu, Wenqi Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.15307)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`PACE`</sup> | How Many Pixels Is a Digit Worth? Place-Aware Coordinate Entropy for GUI Agent Confidence Estimation <br> <sup><sub>*Yunxiang Li, Xixin Wu, Helen Meng*</sub></sup> | [Paper](https://arxiv.org/abs/2609.24277)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`InfiGUI-G1`</sup> | InfiGUI-G1: Advancing GUI Grounding with Adaptive Exploration Policy Optimization <br> <sup><sub>*Yuhang Liu, Zeyu Liu, Shuanghe Zhu, Pengxiang Li, Congkai Xie, Jiasheng Wang, Xavier Hu, Xiaotian Han, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.05731)\|[Code](https://github.com/InfiXAI/InfiGUI-G1) |
| IJCAI<br><sup>2026</sup> | <sup>`--`</sup> | Focus Like a Human: Efficient GUI Grounding via Coarse-to-Fine Visual Attention and Parallel Verification <br> <sup><sub>*Zhenhua Yang, Xiachong Feng, Weihong Zhong, Lunjun Liu, Xiaocheng Feng, Bing Qin*</sub></sup> | [Paper](https://www.ijcai.org/proceedings/2026/49)\|Code |
| COLM<br><sup>2026</sup> | <sup>`--`</sup> | Improving GUI Grounding with Explicit Position-to-Coordinate Mapping <br> <sup><sub>*Suyuchen Wang, Tianyu Zhang, Ahmed Masry, Christopher Pal, Spandana Gella, Bang Liu, Perouz Taslakian*</sub></sup> | [Paper](https://arxiv.org/abs/2510.03230)\|Code |
| ACM MM<br><sup>2026</sup> | <sup>`RankGround`</sup> | RankGround: Efficient High-Resolution GUI Grounding via Lightweight Reranker-Guided Crop Selection <br> <sup><sub>*Liyang Fan, Xinping Bi, Yitai Li, Shuaimin Li, Hui Li, Min Yang*</sub></sup> | [Paper](https://arxiv.org/abs/2609.18690)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`LPO`</sup> | LPO: Towards Accurate GUI Agent Interaction via Location Preference Optimization <br> <sup><sub>*Jiaqi Tang, Yu Xia, Yi-Feng Wu, Yuwei Hu, Yuhui Chen, Qing-Guo Chen, Xiaogang Xu, Xiangyu Wu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.09373)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | Lexical Coupling in GUI Element Grounding: Sentence Embeddings Track Labels across Mobile and Web `Web/Mobile` <br> <sup><sub>*Qijia Chen, Giulio Jacucci*</sub></sup> | [Paper](https://arxiv.org/abs/2608.21794)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`BiGrounder`</sup> | BiGrounder: Bidirectional Training Unlocks the Potential of GUI Grounding <br> <sup><sub>*Dengyao Shi, Tianyu Fu, Fei Hu, Anyang Su, Hanning Wang, Shuo Wang, Minghui Wu, Chenxu Zhao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2611.07765)\|[Code](https://github.com/Spell-shi/BiGrounder) |
| arXiv<br><sup>2026</sup> | <sup>`GroundGUI`</sup> | GroundGUI: GUI Grounding by High-Quality Data and Distillation-to-Reinforcement Learning <br> <sup><sub>*Qingsong Xie, Jiahao Tian, Jiacheng Tang, Zhifeng Li, Madalina Ciobanu, Navan Preet Singh, Qingqing Mao, Ritankar Das*</sub></sup> | [Paper](https://arxiv.org/abs/2610.19100)\|[Code](https://github.com/PrentisAI/GroundGUI) |
| arXiv<br><sup>2026</sup> | <sup>`Seg2Click`</sup> | Seg2Click: Learning Pixel-Level Action Masks for GUI Visual Grounding <br> <sup><sub>*Jingchao Wang, Dingjiang Huang*</sub></sup> | [Paper](https://arxiv.org/abs/2610.16234)\|[Code](https://github.com/jcwang0602/Seg2Click) |
| arXiv<br><sup>2026</sup> | <sup>`ConClick`</sup> | ConClick: Element-Wise Contrastive Learning Improves GUI Grounding <br> <sup><sub>*Ruotian Zhang, Yuhui Zhang, Junzhe Huang, Yu Xin, Hehe Fan, Xiaoxiao Sun*</sub></sup> | [Paper](https://arxiv.org/abs/2610.13268)\|[Code](https://github.com/zhangruotian/ConClick) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Lens`</sup> | GUI-Lens: Enabling Precise GUI Grounding for Off-the-Shelf VLMs via Coarse-to-Fine Cropping <br> <sup><sub>*Zichuan Fu, Shirong Wang, Wenlin Zhang, Guojing Li, Yimin Deng, Jingtong Gao, Junjia Qi, Hanyu Yan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.03270)\|[Code](https://github.com/wangshirong123/GUI-Lens) |
| arXiv<br><sup>2026</sup> | <sup>`InnerZoom`</sup> | One Forward Beats Two: InnerZoom for Accurate and Efficient GUI Grounding <br> <sup><sub>*Chen Liu, Ling Chen, Hanzhang Zhou, Liangyu Chen, Chenglin Cai, Xin Yu, Steven Hoi, Yue Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.30084)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`GoClick`</sup> | GoClick: Lightweight Element Grounding Model for Autonomous GUI Interaction <br> <sup><sub>*Hongxin Li, Yuntao Chen, Zhaoxiang Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2604.23941)\|[Code](https://github.com/ZJULiHongxin/GoClick) |
| arXiv<br><sup>2026</sup> | <sup>`Propose-then-Critic`</sup> | Measure Twice, Click Once: Co-evolving Proposer and Visual Critic via Reinforcement Learning for GUI Grounding <br> <sup><sub>*Wenkai Wang, Xiyun Li, Hongcan Guo, Wenhao Yu, Tianqing Fang, Haitao Mi, Dong Yu, Shengyu Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2604.21268)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Zoomer`</sup> | UI-Zoomer: Uncertainty-Driven Adaptive Zoom-In for GUI Grounding <br> <sup><sub>*Fei Tang, Bofan Chen, Zhengxi Lu, Tongbo Chen, Songqin Nong, Tao Jiang, Wenhao Xu, Weiming Lu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.14113)\|[Code](https://github.com/ZJU-REAL/UI-Zoomer) |
| arXiv<br><sup>2026</sup> | <sup>`POINTS-GUI-G`</sup> | POINTS-GUI-G: GUI-Grounding Journey <br> <sup><sub>*Zhongyin Zhao, Yuan Liu, Yikun Liu, Haicheng Wang, Le Tian, Xiao Zhou, Yangxiu You, Zilin Yu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.06391)\|[Code](https://github.com/Tencent/POINTS-GUI) |
| arXiv<br><sup>2026</sup> | <sup>`SafeGround`</sup> | SafeGround: Know When to Trust GUI Grounding Models via Uncertainty Calibration <br> <sup><sub>*Qingni Wang, Yue Fan, Xin Eric Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2602.02419)\|[Code](https://github.com/UCSB-AI/SAFEGROUND) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Eyes`</sup> | GUI-Eyes: Tool-Augmented Perception for Visual Grounding in GUI Agents <br> <sup><sub>*Chen Chen, Jiawei Shao, Dakuan Lu, Haoyi Hu, Xiangcheng Liu, Hantao Yao, Wu Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2601.09770)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`V2P`</sup> | V2P: Visual Attention Calibration for GUI Grounding via Background Suppression and Center Peaking <br> <sup><sub>*Jikai Chen, Long Chen, Dong Wang, Qinglin Su, Zhixuan Chu, Bingguang Hao, Leilei Gan, Chenyi Zhuang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.06899)\|Code |

</details>

<details>
<summary><h3>2025</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`GUI-Actor`</sup> | GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents `Cross-platform` <br> <sup><sub>*Qianhui Wu, Kanzhi Cheng, Rui Yang, Chaoyun Zhang, Jianwei Yang, Huiqiang Jiang, Jian Mu, Baolin Peng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.03143)\|[Code](https://github.com/microsoft/GUI-Actor) |
| NeurIPS<br><sup>2025</sup> | <sup>`Jedi`</sup> | Scaling Computer-Use Grounding via User Interface Decomposition and Synthesis `Desktop` <sub>![OSWorld-G](https://img.shields.io/badge/OSWorld--G-grey)</sub> <br> <sup><sub>*Tianbao Xie, Jiaqi Deng, Xiaochuan Li, Junlin Yang, Haoyuan Wu, Jixuan Chen, Wenjing Hu, Xinyuan Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2505.13227)\|[Code](https://github.com/xlang-ai/OSWorld-G) |
| ICLR<br><sup>2025</sup> | <sup>`OS-Atlas`</sup> | OS-ATLAS: A Foundation Action Model for Generalist GUI Agents `Cross-platform` <sub>![ScreenSpot-v2](https://img.shields.io/badge/ScreenSpot--v2-grey)</sub> <br> <sup><sub>*Zhiyong Wu, Zhenyu Wu, Fangzhi Xu, Yian Wang, Qiushi Sun, Chengyou Jia, Kanzhi Cheng, Zichen Ding, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.23218)\|[Code](https://github.com/OS-Copilot/OS-Atlas) |
| ICLR<br><sup>2025</sup> | <sup>`Ferret-UI 2`</sup> | Ferret-UI 2: Mastering Universal User Interface Understanding Across Platforms `Cross-platform` <br> <sup><sub>*Zhangheng Li, Keen You, Haotian Zhang, Di Feng, Harsh Agrawal, Xiujun Li, Mohana Prasad Sathya Moorthy, Jeff Nichols, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.18967)\|Code |
| ICLR<br><sup>2025</sup> | <sup>`UGround`</sup> | Navigating the Digital World as Humans Do: Universal Visual Grounding for GUI Agents `Cross-platform` <br> <sup><sub>*Boyu Gou, Ruohan Wang, Boyuan Zheng, Yanan Xie, Cheng Chang, Yiheng Shu, Huan Sun, Yu Su*</sub></sup> | [Paper](https://arxiv.org/abs/2410.05243)\|[Code](https://github.com/OSU-NLP-Group/UGround) |
| ICCV<br><sup>2025</sup> | <sup>`RegionFocus`</sup> | Visual Test-time Scaling for GUI Agent Grounding `Cross-platform` <br> <sup><sub>*Tiange Luo, Lajanugen Logeswaran, Justin Johnson, Honglak Lee*</sub></sup> | [Paper](https://arxiv.org/abs/2505.00684)\|[Code](https://github.com/tiangeluo/RegionFocus) |
| ACL Findings<br><sup>2025</sup> | <sup>`Aria-UI`</sup> | Aria-UI: Visual Grounding for GUI Instructions `Cross-platform` <br> <sup><sub>*Yuhao Yang, Yue Wang, Dongxu Li, Ziyang Luo, Bei Chen, Chao Huang, Junnan Li*</sub></sup> | [Paper](https://arxiv.org/abs/2412.16256)\|[Code](https://github.com/AriaUI/Aria-UI) |
| arXiv<br><sup>2025</sup> | <sup>`Phi-Ground`</sup> | Phi-Ground Tech Report: Advancing Perception in GUI Grounding `Cross-platform` <br> <sup><sub>*Miaosen Zhang, Ziqiang Xu, Jialiang Zhu, Qi Dai, Kai Qiu, Yifan Yang, Chong Luo, Tianyi Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.23779)\|[Code](https://github.com/zhangmiaosen2000/Phi-Ground) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ECCV<br><sup>2024</sup> | <sup>`Ferret-UI`</sup> | Ferret-UI: Grounded Mobile UI Understanding with Multimodal LLMs `Mobile` <br> <sup><sub>*Keen You, Haotian Zhang, Eldon Schoop, Floris Weers, Amanda Swearngin, Jeffrey Nichols, Yinfei Yang, Zhe Gan*</sub></sup> | [Paper](https://arxiv.org/abs/2404.05719)\|[Code](https://github.com/apple/ml-ferret) |
| ACL<br><sup>2024</sup> | <sup>`SeeClick`</sup> | SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents `Cross-platform` <sub>![ScreenSpot](https://img.shields.io/badge/ScreenSpot-grey)</sub> <br> <sup><sub>*Kanzhi Cheng, Qiushi Sun, Yougang Chu, Fangzhi Xu, Yantao Li, Jianbing Zhang, Zhiyong Wu*</sub></sup> | [Paper](https://arxiv.org/abs/2401.10935)\|[Code](https://github.com/njucckevin/SeeClick) |
| IJCAI<br><sup>2024</sup> | <sup>`ScreenAI`</sup> | ScreenAI: A Vision-Language Model for UI and Infographics Understanding <br> <sup><sub>*Gilles Baechler, Srinivas Sunkara, Maria Wang, Fedir Zubach, Hassan Mansoor, Vincent Etter, Victor Cărbune, Jason Lin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2402.04615)\|[Data](https://github.com/google-research-datasets/screen_annotation) |
| arXiv<br><sup>2024</sup> | <sup>`Ponder & Press`</sup> | Ponder & Press: Advancing Visual GUI Agent towards General Computer Control `Cross-platform` <br> <sup><sub>*Yiqin Wang, Haoji Zhang, Jingqi Tian, Yansong Tang*</sub></sup> | [Paper](https://arxiv.org/abs/2412.01268)\|[Project](https://invinciblewyq.github.io/ponder-press-page/) |
| arXiv<br><sup>2024</sup> | <sup>`OmniParser`</sup> | OmniParser for Pure Vision Based GUI Agent `Cross-platform` <br> <sup><sub>*Yadong Lu, Jianwei Yang, Yelong Shen, Ahmed Awadallah*</sub></sup> | [Paper](https://arxiv.org/abs/2408.00203)\|[Code](https://github.com/microsoft/OmniParser) |

</details>

<details>
<summary><h3>2023 & Earlier</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2023</sup> | <sup>`Pix2Struct`</sup> | Pix2Struct: Screenshot Parsing as Pretraining for Visual Language Understanding <br> <sup><sub>*Kenton Lee, Mandar Joshi, Iulia Turc, Hexiang Hu, Fangyu Liu, Julian Eisenschlos, Urvashi Khandelwal, Peter Shaw, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2210.03347)\|[Code](https://github.com/google-research/pix2struct) |
| ICLR<br><sup>2023</sup> | <sup>`Spotlight`</sup> | Spotlight: Mobile UI Understanding using Vision-Language Models with a Focus `Mobile` <br> <sup><sub>*Gang Li, Yang Li*</sub></sup> | [Paper](https://arxiv.org/abs/2209.14927)\|Code |
| arXiv<br><sup>2023</sup> | <sup>`SoM`</sup> | Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V <br> <sup><sub>*Jianwei Yang, Hao Zhang, Feng Li, Xueyan Zou, Chunyuan Li, Jianfeng Gao*</sub></sup> | [Paper](https://arxiv.org/abs/2310.11441)\|[Code](https://github.com/microsoft/SoM) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="agent-frameworks">🧩 Agent Frameworks</h2></summary>

> Prompt-based, modular and multi-agent systems built on top of (M)LLMs, including memory and self-improvement.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Agent Frameworks))
    Multi-agent Systems
      Mobile-Agent-v2 · Mobile-Agent-E
      Agent S · S2 · S3
      OS-Symphony
      JarvisGUI
      mobile-use
    Planning & Verification
      Co-EPG
      VeriGUI
      V-Droid
      VLAA-GUI
      HAR
    Memory & Skills
      AWM
      SE-GA
      EchoTrail-GUI
      CUA-Skill · WebXSkill
      SCAFFOLD · SCOPE
    Hybrid GUI + Code & Tools
      CoAct-1
      HybridCUA
      AppAgent-Claw
      UFO²
      Terminal Agents
    Exploration & Experience
      AppAgent · AppAgent v2
      AutoDroid · AutoDroid-V2
      PEEU
      ExpSeek
      Learning from Failure
    Efficiency
      Prune4Web
      FocusAgent
      ST-Lite
      JIT-Planner
      EcoAgent
    Classic Agents
      SeeAct
      Agent-E
      Cradle
      OS-Copilot
      UFO
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`SCOPE`</sup> | From Local Skills to Long-Horizon Web Tasks: Progressive Skill Exploration for LLM Web Agents `Web` <br> <sup><sub>*Xueyang Feng, Xiaohe Bo, Xu Chen, Quanyu Dai, Feng Wen*</sub></sup> | [Paper](https://arxiv.org/abs/2611.03116)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`WebNavigator`</sup> | WebNavigator: Global Web Navigation via Interaction Graph Retrieval `Web` <br> <sup><sub>*Xuanwang Zhang, Yuteng Han, Jinnan Qi, Xinyu Liu, Kunze Meng, Mulong Xie, Zhen Wu, Xinyu Dai*</sub></sup> | [Paper](https://arxiv.org/abs/2603.20366)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`NesyProAct`</sup> | NesyProAct: Proactive Neural-Symbolic Control for Web Agents `Web` <br> <sup><sub>*Tianyi Tang, Keyi Xiang, Jie-Jing Shao, Yueming Lyu, Ivor Tsang, Yew Soon Ong, Haiyan Yin*</sub></sup> | [Paper](https://openreview.net/forum?id=tPE2kMl83k)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`EFR`</sup> | Reflection with Action-Induced Visual Differences for Desktop GUI Agents `Desktop` <br> <sup><sub>*Yijie Ma, Chaoyue Niu, Fan Wu, Guihai Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2608.24015)\|[Code](https://github.com/JXMYJ/EFR) |
| NeurIPS<br><sup>2026</sup> | <sup>`CI4A`</sup> | CI4A: Semantic Component Interfaces for Agents Empowering Web Automation `Web` <br> <sup><sub>*Zhi Qiu, Jiazheng Sun, Chenxiao Xia, Jun Zheng, Xin Peng*</sub></sup> | [Paper](https://arxiv.org/abs/2601.14790)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`SeaPilot`</sup> | SeaPilot: Mobile Agent with Self-refining Environment Alignment `Mobile` <br> <sup><sub>*Zhigang Zuo, Senyao Li, Yufeng Jiang, Haozhao Wang, Yichen Li, Wenchao Xu, Jingcai Guo, Ruixuan Li*</sub></sup> | [Paper](https://openreview.net/forum?id=YWAfNSzOLA)\|[Code](https://github.com/zuoyerumeng/SeaPilot) |
| NeurIPS<br><sup>2026</sup> | <sup>`DiagEval`</sup> | DiagEval: Trajectory-Conditioned Diagnosis for Reliable Software Evaluation with GUI Agents `Desktop` <br> <sup><sub>*Sirui Hong, Liuzhijie, Tengfei Li, Wei Tao, Yifan Wu, Chenglin Wu*</sub></sup> | [Paper](https://arxiv.org/abs/2605.17439)\|[Code](https://github.com/scutGit/DiagEval) |
| NeurIPS<br><sup>2026</sup> | <sup>`SkillMigrator`</sup> | Beyond Domains: Reusing Web Skills via Transferable Interaction Patterns `Web` <br> <sup><sub>*Shiqi He, Yue Cui, Feijie Wu, Xinyu Ma, Jiaheng Lu, Yaliang Li, Bolin Ding, Mosharaf Chowdhury*</sub></sup> | [Paper](https://arxiv.org/abs/2606.17645)\|Code |
| ICML<br><sup>2026</sup> | <sup>`JIT-Planner`</sup> | Agent JIT Compilation for Latency-Optimizing Web Agent Planning and Scheduling `Web` <br> <sup><sub>*Caleb Winston, Ron Yifeng Wang, Azalia Mirhoseini, Christos Kozyrakis*</sub></sup> | [Paper](https://arxiv.org/abs/2605.21470)\|Code |
| ICML<br><sup>2026</sup> | <sup>`AutoRPA`</sup> | AutoRPA: Efficient GUI Automation through LLM-Driven Code Synthesis from Interactions `Desktop` <br> <sup><sub>*Minghao Chen, Xinyi Hu, Zhou Yu, Yufei Yin*</sub></sup> | [Paper](https://arxiv.org/abs/2605.21082)\|Code |
| ICML<br><sup>2026</sup> | <sup>`SE-GA`</sup> | SE-GA: Memory-Augmented Self-Evolution for GUI Agents `Mobile` <br> <sup><sub>*Shilong Jin, Lanjun Wang, Zhuosheng Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2605.16883)\|[Code](https://github.com/jinshilong-dev/SE-GA) |
| ICML<br><sup>2026</sup> | <sup>`Typed Actions`</sup> | Web Agents Should Use Typed Actions Instead of Click-Based Browsing `Web` <br> <sup><sub>*Linxi Jiang, Rui Xi, Zhijie Liu, Shuo Chen, Zhiqiang Lin, Suman Nath*</sub></sup> | [Paper](https://arxiv.org/abs/2602.17245)\|Code |
| ICML<br><sup>2026</sup> | <sup>`EAM`</sup> | Executable Agentic Memory for GUI Agent `Mobile` <br> <sup><sub>*Zerui Qin, Sheng Yue, Xingyuan Hua, Yongjian Fu, Ju Ren*</sub></sup> | [Paper](https://arxiv.org/abs/2605.12294)\|Code |
| ICML<br><sup>2026</sup> | <sup>`DMS`</sup> | Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution <br> <sup><sub>*Hongze Mi, Yibo Feng, Wenjie Lu, Song Cao, Jinyuan Li, Yanming Li, Xuelin Zhang, Haotian Luo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.22528)\|Code |
| ICML<br><sup>2026</sup> | <sup>`DocOS`</sup> | DocOS: Towards Proactive Document-Guided Actions in GUI Agents `Web` <sub>![DocOS](https://img.shields.io/badge/DocOS-grey)</sub> <br> <sup><sub>*Jingjing Liu, Ziye Huang, Zihao Cheng, Zeming Liu, Jiahong Wu, Yuhang Guo, Kehai Chen, Yunhong Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.18048)\|Code |
| ICLR<br><sup>2026</sup> | <sup>`CoAct-1`</sup> | CoAct-1: Computer-using Multi-Agent System with Coding Actions `Desktop` <br> <sup><sub>*Linxin Song, Yutong Dai, Viraj Prabhu, Jieyu Zhang, Taiwei Shi, Li Li, Junnan Li, Silvio Savarese, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.03923)\|Code |
| ICLR<br><sup>2026</sup> | <sup>`Web-CogReasoner`</sup> | Web-CogReasoner: Towards Multimodal Knowledge-Induced Cognitive Reasoning for Web Agents `Web` <br> <sup><sub>*Yuhan Guo, Cong Guo, Aiwen Sun, Hongliang He, Xinyu Yang, Yue Lu, Yingji Zhang, Xuntao Guo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.01858)\|[Code](https://github.com/Gnonymous/Web-CogReasoner) |
| CVPR<br><sup>2026</sup> | <sup>`StaR`</sup> | See, Think, Act: Teaching Multimodal Agents to Effectively Interact with GUI by Identifying Toggles `Mobile` <br> <sup><sub>*Zongru Wu, Rui Mao, Zhiyuan Tian, Pengzhou Cheng, Tianjie Ju, Zheng Wu, Lingzhong Dong, Haiyue Sheng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.13615)\|[Code](https://github.com/ZrW00/StaR) |
| ECCV<br><sup>2026</sup> | <sup>`AnchorGUI`</sup> | AnchorGUI: Asymmetric Memory for Dual-Scale Learning in GUI Navigation `Mobile` <br> <sup><sub>*Shengjie Jin, Zelong Sun, Hengbo Xu, Yanbiao Ma, Zhiwu Lu*</sub></sup> | [Paper](https://arxiv.org/abs/2609.15457)\|Code |
| ECCV<br><sup>2026</sup> | <sup>`--`</sup> | Learning from Failure: Inference-Time Self-Improvement for Computer-Use Agents `Desktop` <br> <sup><sub>*Xueqiao Sun, Xiaohan Wang, Ludwig Schmidt, Serena Yeung-Levy, Yuhui Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.31270)\|Code |
| ECCV<br><sup>2026</sup> | <sup>`GUIDE`</sup> | GUIDE: Resolving Domain Bias in GUI Agents through Real-Time Web Video Retrieval and Plug-and-Play Annotation `Desktop` <br> <sup><sub>*Rui Xie, Zhi Gao, Chenrui Shi, Zirui Shang, Lu Chen, Qing Li*</sub></sup> | [Paper](https://arxiv.org/abs/2603.26266)\|[Project](https://sharryXR.github.io/GUIDE/) |
| ACL<br><sup>2026</sup> | <sup>`PEEU`</sup> | Empowering GUI Agents via Autonomous Experience Exploration and Hindsight Experience Utilization for Task Planning `Cross-platform` <br> <sup><sub>*Tianyi Men, Zhuoran Jin, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao*</sub></sup> | [Paper](https://arxiv.org/abs/2606.27330)\|Code |
| ACL<br><sup>2026</sup> | <sup>`VeriGUI`</sup> | Don't Act Blindly: Robust GUI Automation via Action-Effect Verification and Self-Correction `Mobile` <br> <sup><sub>*Yuzhe Zhang, Xianwei Xue, Xingyong Wu, Mengke Chen, Chen Liu, Xinran He, Run Shao, Feiran Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.05477)\|Code |
| ACL<br><sup>2026</sup> | <sup>`--`</sup> | Why Do LLM-based Web Agents Fail? A Hierarchical Planning Perspective `Web` <br> <sup><sub>*Mohamed Aghzal, Gregory J. Stein, Ziyu Yao*</sub></sup> | [Paper](https://arxiv.org/abs/2603.14248)\|Code |
| ACL<br><sup>2026</sup> | <sup>`WebClipper`</sup> | WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning `Web` <br> <sup><sub>*Junjie Wang, Zequn Xie, Dan Yang, Jie Feng, Yue Shen, Duolin Sun, Meixiu Long, Yihan Jiao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.12852)\|Code |
| ACL<br><sup>2026</sup> | <sup>`RISK`</sup> | RISK: A Framework for GUI Agents in E-commerce Risk Management `Web` <br> <sup><sub>*Renqi Chen, Zeyin Tao, Jianming Guo, Jingzhe Zhu, Yiheng Peng, Qingqing Sun, Tianyi Zhang, Shuai Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2509.21982)\|Code |
| ACL<br><sup>2026</sup> | <sup>`Mango`</sup> | Mango: Multi-Agent Web Navigation via Global-View Optimization `Web` <br> <sup><sub>*Weixi Tong, Yifeng Di, Tianyi Zhang*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.646/)\|[Code](https://github.com/VichyTong/Mango) |
| ACL<br><sup>2026</sup> | <sup>`Branch-and-Browse`</sup> | Branch-and-Browse: Efficient and Controllable Web Exploration with Tree-Structured Reasoning and Action Memory `Web` <br> <sup><sub>*Shiqi He, Yue Cui, Xinyu Ma, Yaliang Li, Bolin Ding, Mosharaf Chowdhury*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.838/)\|Code |
| ACL<br><sup>2026</sup> | <sup>`MaDS`</sup> | MaDS: Long-Horizon GUI Automation via Synergizing Dual-Layer Memory and Multi-Round Debate `Mobile` <sub>![MaDS-Benchmark](https://img.shields.io/badge/MaDS--Benchmark-grey)</sub> <br> <sup><sub>*Pengchen Chen, Shi Chen, Qiming Ye, Xinli Chen, Xinran Li, Wei Xiang*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1202/)\|Code |
| ACL<br><sup>2026</sup> | <sup>`MAGNET`</sup> | MAGNET: Towards Adaptive GUI Agents with Memory-Driven Knowledge Evolution `Mobile` <br> <sup><sub>*Libo Sun, Jiwen Zhang, Siyuan Wang, Zhongyu Wei*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1299/)\|Code |
| ACL<br><sup>2026</sup> | <sup>`PersonalAlign`</sup> | PersonalAlign: Hierarchical Implicit Intent Alignment for Personalized GUI Agent with Long-Term User-Centric Records `Mobile` <sub>![AndroidIntent](https://img.shields.io/badge/AndroidIntent-grey)</sub> <br> <sup><sub>*Yibo Lyu, Gongwei Chen, Rui Shao, Weili Guan, Liqiang Nie*</sub></sup> | [Paper](https://arxiv.org/abs/2601.09636)\|Code |
| ACL<br><sup>2026</sup> | <sup>`NestBrowse`</sup> | Nested Browser-Use Learning for Agentic Information Seeking `Web` <br> <sup><sub>*Baixuan Li, Jialong Wu, Wenbiao Yin, Kuan Li, Zhongwang Zhang, Huifeng Yin, Zhengwei Tao, Liwen Zhang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1049/)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`JarvisGUI`</sup> | JarvisGUI: Towards Cross-Device GUI Agents with Dynamic Task Composition `Cross-platform` <br> <sup><sub>*Zixiang Chen, Yuheng Lu, Zihao Cheng, Zeming Liu, Jizeng Bai, Ziye Huang, Zhiyin Lin, Zihan Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.10451)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`SCAFFOLD`</sup> | SCAFFOLD: Self-Improving Web Agents via Recursive Parametric Skill Abstraction `Web` <br> <sup><sub>*Bowei He, Xiaokun Zhang, Meng Ding, Xue Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2609.05511)\|[Code](https://github.com/BokwaiHo/SCAFFOLD) |
| EMNLP<br><sup>2026</sup> | <sup>`--`</sup> | Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents `Web` <br> <sup><sub>*Sina Hajimiri, Masih Aminbeidokhti, Jose Dolz, Ismail Ben Ayed, Issam H. Laradji, Spandana Gella, Nicolas Gontier*</sub></sup> | [Paper](https://arxiv.org/abs/2606.15017)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`WebTraveler`</sup> | WebTraveler: A Multi-Agent Framework for Continuous Exploration in Website Traversal `Web` <br> <sup><sub>*Rongchang Li, Yang Shen, Gan Tang, Zizhao Zhang, Shuai Zhang, Haipang WU, Xi Li*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.903/)\|[Code](https://github.com/RongchangLi/WebTraveler) |
| EMNLP<br><sup>2026</sup> | <sup>`PRPF`</sup> | Perceive Before Reasoning: A Pre-Reasoning Perception Framework for Efficient and Reliable Proactive Mobile Agents `Mobile` <br> <sup><sub>*Zhijie Ding, Weinan Hong, ZiCheng Zhu, Lei Li, Dezhi Kong, Wang Hao, Peng Zhou, Xuchu Jiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.03236)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`SCoR`</sup> | Beyond Planning: Sparse Context Reset for Long-Horizon GUI Agents `Desktop` <br> <sup><sub>*Weiyao Huang, Xinye Wu, Zeming Liu, Xiaoyu Shen, Yunpu Ma*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.1634/)\|[Code](https://github.com/huia711/SCoR) |
| EMNLP<br><sup>2026</sup> | <sup>`WebSync`</sup> | WebSync: A Self-Evolving Web Agent Framework for Co-Evolving Strategic Advice and Executable Skills `Web` <br> <sup><sub>*Yuanlei Wang, Haohao Luo, Zihao Yi, Ying Shen, Liang Lin*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.2238/)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`Prune4Web`</sup> | Prune4Web: DOM Tree Pruning Programming for Web Agent `Web` <br> <sup><sub>*Jiayuan Zhang, Kaiquan Chen, Zhihao Lu, Enshen Zhou, Qian Yu, Jing Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2511.21398)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`Co-EPG`</sup> | Co-EPG: A Framework for Co-Evolution of Planning and Grounding in Autonomous GUI Agents `Mobile` <br> <sup><sub>*Yuan Zhao, Hualei Zhu, Tingyu Jiang, Shen Li, Xiaohang Xu, Hao Henry Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2511.10705)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`HAR`</sup> | History-Aware Reasoning for GUI Agents `Mobile` <br> <sup><sub>*Ziwei Wang, Leyang Yang, Xiaoxuan Tang, Sheng Zhou, Dajun Chen, Wei Jiang, Yong Li*</sub></sup> | [Paper](https://arxiv.org/abs/2511.09127)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`EcoAgent`</sup> | EcoAgent: An Efficient Device-Cloud Collaborative Multi-Agent Framework for Mobile Automation `Mobile` <br> <sup><sub>*Biao Yi, Xavier Hu, Yurun Chen, Shengyu Zhang, Hongxia Yang, Fan Wu*</sub></sup> | [Paper](https://arxiv.org/abs/2505.05440)\|[Code](https://github.com/Yi-Biao/EcoAgent) |
| MobiCom<br><sup>2026</sup> | <sup>`V-Droid`</sup> | Advancing Mobile GUI Agents: A Verifier-Driven Approach to Practical Deployment `Mobile` <br> <sup><sub>*Gaole Dai, Shiqi Jiang, Ting Cao, Yuanchun Li, Yuqing Yang, Rui Tan, Mo Li, Lili Qiu*</sub></sup> | [Paper](https://arxiv.org/abs/2503.15937)\|[Code](https://github.com/V-Droid-Agent/V-Droid) |
| COLM<br><sup>2026</sup> | <sup>`Tool Illusion`</sup> | The Tool Illusion: Rethinking Tool Use in Web Agents `Web` <br> <sup><sub>*Renze Lou, Baolin Peng, Wenlin Yao, Qianhui Wu, Hao Cheng, Suman Nath, Wenpeng Yin, Jianfeng Gao*</sub></sup> | [Paper](https://arxiv.org/abs/2604.03465)\|Code |
| TMLR<br><sup>2026</sup> | <sup>`Terminal Agents`</sup> | Terminal Agents Suffice for Enterprise Automation `Web` <br> <sup><sub>*Patrice Bechard, Orlando Marquez Ayala, Emily Chen, Jordan Skelton, Sagar Davasam, Srinivas Sunkara, Vikas Yadav, Sai Rajeswar*</sub></sup> | [Paper](https://arxiv.org/abs/2604.00073)\|[Code](https://github.com/ServiceNow/starshell) |
| TMLR<br><sup>2026</sup> | <sup>`FocusAgent`</sup> | FocusAgent: Simple Yet Effective Ways of Trimming the Large Context of Web Agents `Web` <br> <sup><sub>*Imene Kerboua, Sahar Omidi Shayegan, Megh Thakkar, Xing Han Lù, Léo Boisvert, Massimo Caccia, Jérémy Espinas, Alexandre Aussem, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2510.03204)\|Code |
| TMLR<br><sup>2026</sup> | <sup>`Agent S3`</sup> | Scaling Agents for Computer Use `Desktop` <br> <sup><sub>*Gonzalo Gonzalez-Pumariega, Vincent Tu, Chih-Lun Lee, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2510.02250)\|[Code](https://github.com/simular-ai/Agent-S) |
| ACL Findings<br><sup>2026</sup> | <sup>`LAMO`</sup> | Towards Scalable Lightweight GUI Agents via Multi-role Orchestration `Mobile` <br> <sup><sub>*Ziwei Wang, Junjie Zheng, Leyang Yang, Sheng Zhou, Xiaoxuan Tang, Zhouhua Fang, Zhiwei Liu, Dajun Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.13488)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`UILoop`</sup> | What's Missing in Screen-to-Action? Towards a UI-in-the-Loop Paradigm for Multimodal GUI Reasoning `Mobile` <br> <sup><sub>*Songze Li, Xiaoke Guo, Tianqi Liu, Biao Yi, Zhaoyan Gong, Zhiqiang Liu, Huajun Chen, Wen Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2604.06995)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`ExpSeek`</sup> | ExpSeek: Self-Triggered Experience Seeking for Web Agents `Web` <br> <sup><sub>*Wenyuan Zhang, Xinghua Zhang, Haiyang Yu, Shuaiyi Nie, Bingli Wu, Juwei Yue, Tingwen Liu, Yongbin Li*</sub></sup> | [Paper](https://arxiv.org/abs/2601.08605)\|[Code](https://github.com/WYRipple/ExpSeek) |
| ACL Findings<br><sup>2026</sup> | <sup>`--`</sup> | Does Chain-of-Thought Reasoning Help Mobile GUI Agents? An Empirical Study `Mobile` <br> <sup><sub>*Li Zhang, Longxi Gao, Mengwei Xu*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.392/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`HyMEM`</sup> | Hybrid Self-evolving Structured Memory for Computer-Use Agents `Desktop` <br> <sup><sub>*Sibo Zhu, Wenyi WU, Kun Zhou, Stephen Wang, Biwei Huang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.549/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`WebDART`</sup> | WebDART: Dynamic Decomposition and Re-planning for Complex Web Tasks `Web` <br> <sup><sub>*Jingbo Yang, Bairu Hou, Wei Wei, Shiyu Chang, Yujia Bao*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.568/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`HiSA`</sup> | HiSA: Hierarchical State Abstraction for Scalable GUI Agents <br> <sup><sub>*Weiming Li, Hye-young Paik, Yulei Sui*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.581/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`WebUncertainty`</sup> | WebUncertainty: Dual-Level Uncertainty Driven Planning and Reasoning For Autonomous Web Agent `Web` <br> <sup><sub>*Lingfeng Zhang, Yongan Sun, Jinpeng Hu, Hui Ma, Ying Yang, Kuien Liu, Zenglin Shi, Meng Wang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.637/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`D-Artemis`</sup> | D-Artemis: A Deliberative Cognitive Framework for Mobile GUI Multi-Agents `Mobile` <br> <sup><sub>*Hongze Mi, Yibo Feng, WenJie Lu, Yuqi Wang, Jinyuan Li, Song Cao, He Cui, Tengfei Tian, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.681/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`GUITester`</sup> | GUITester: Enabling GUI Agents for Exploratory Defect Discovery <sub>![GUITestBench](https://img.shields.io/badge/GUITestBench-grey)</sub> <br> <sup><sub>*Yifei Gao, Jiang Wu, Xiaoyi Chen, Yifan Yang, Zhe Cui, Tianyi Ma, Jiaming Zhang, Jitao Sang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.946/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`Me-Agent`</sup> | Me-Agent: A Personalized Mobile Agent with Two-Level User Habit Learning for Enhanced Interaction `Mobile` <br> <sup><sub>*Shuoxin Wang, Chang Liu, Gowen Loo, Lifan Zheng, Kaiwen Wei, Huanqian Yan, Xinyi Zeng, Jingyuan Zhang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1211/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`WASP`</sup> | Web Sitemap Knowledge Can Enhance Autonomous Browsing `Web` <br> <sup><sub>*Yuyao Zhang, Hongyu Lu, Jiajie Jin, Hongjin Qian, Shiyu Li, Zhao Yang, Yutao Zhu, Ji-Rong Wen, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1465/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`LearnAct`</sup> | LearnAct: Few-Shot Mobile GUI Agent with a Unified Demonstration Benchmark `Mobile` <sub>![LearnGUI](https://img.shields.io/badge/LearnGUI-grey)</sub> <br> <sup><sub>*Guangyi Liu, Pengxiang Zhao, Liang Liu, Zhiming Chen, Yuxiang Chai, Yaozhen Liang, WenHao Wang, Siheng Chen, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1491/)\|[Project](https://lgy0404.github.io/LearnAct) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`WebXSkill`</sup> | WebXSkill: Skill Learning for Autonomous Web Agents `Web` <br> <sup><sub>*Zhaoyang Wang, Qianhui Wu, Xuchao Zhang, Chaoyun Zhang, Wenlin Yao, Fazle Elahi Faisal, Baolin Peng, Si Qin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.13318)\|[Code](https://github.com/aiming-lab/WebXSkill) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ST-Lite`</sup> | ST-Lite: Training-Free KV Cache Compression with Spatio-Trajectory Guidance for Long-Horizon GUI Agents `Mobile` <br> <sup><sub>*Bowen Zhou, Zhou Xu, Wanli Li, Jingyu Xiao, Pingan Gan, Haoqian Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2603.00188)\|[Code](https://github.com/BouwenZhou/ST-Lite) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`TraceWeaver`</sup> | TraceWeaver: Language-Conditioned Action Selection for Web Agents via Coupled Rollouts and Episodic Memory `Web` <br> <sup><sub>*Shuang Cao, Rui Li, Louise Ruihua Liu, Alexandre Duprey*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.51/)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`CUADebug`</sup> | CUADebug: Diagnosing and Repairing Computer-Use Agent Failures `Desktop` <br> <sup><sub>*Weijia Zhang, Kunlun Zhu, Zeyi Liu, Yinting Chen, Tianyi Ma, Jiateng Liu, Jiaxun Zhang, Bingxuan Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.02643)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`SAPA`</sup> | SAPA: a Situation-Augmented Personalized web Agent `Web` <br> <sup><sub>*Qianyue Li, Bin Ji, Xiaodong Liu, Shasha Li, Xiaopeng Li, Yueyu Wang, Xinran Hong, Ma Jun, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.1001/)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`P2A`</sup> | Probe to Act: Elevating Browser-Use Agent via Active Visual Probing `Web` <br> <sup><sub>*Keliang Li, Heng Wang, Chen Hu, Daxin Jiang, Hong Chang, Shiguang Shan*</sub></sup> | [Paper](https://arxiv.org/abs/2609.33646)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ASIL`</sup> | ASIL: Replacing Screenshot-and-Click with Structured State and Semantic Actions `Desktop` <br> <sup><sub>*Rui Xie, Lu Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2608.26991)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | Modeling Distinct Human Interaction in Web Agents `Web` <sub>![CowCorpus](https://img.shields.io/badge/CowCorpus-grey)</sub> <br> <sup><sub>*Faria Huq, Zora Zhiruo Wang, Zhanqiu Guo, Venu Arvind Arangarajan, Tianyue Ou, Frank F. Xu, Shuyan Zhou, Graham Neubig, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.17588)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ReVision`</sup> | ReVision: Scaling Computer-Use Agents via Temporal Visual Redundancy Reduction `Desktop` <br> <sup><sub>*Amirhossein Abaskohi, Yuhang He, Peter West, Giuseppe Carenini, Pranit Chawla, Vibhav Vineet*</sub></sup> | [Paper](https://arxiv.org/abs/2605.11212)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`Play2Code`</sup> | GUI Agents for Continual Game Generation `Web` <sub>![PlaytestArena](https://img.shields.io/badge/PlaytestArena-grey)</sub> <br> <sup><sub>*Yixu Huang, Bo Li, Li Na, Zhe Wang, Kaijie Chen, Haonan Ge, Qingyi Si, Yuanzhe Shen, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.1100/)\|Code |
| CVPR Findings<br><sup>2026</sup> | <sup>`EchoTrail-GUI`</sup> | EchoTrail-GUI: Building Actionable Memory for GUI Agents via Critic-Guided Self-Exploration `Mobile` <br> <sup><sub>*Runze Li, Yuwen Zhai, Bo Xu, LiWu Xu, Nian Shi, Wei Zhang, Ran Lin, Liang Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2512.19396)\|Code |
| EMNLP Demo<br><sup>2026</sup> | <sup>`TraceFork`</sup> | TraceFork: A System for Inspecting GUI-Agent Trajectory Forks `Web` <br> <sup><sub>*Yuzhang Zhong, Stephen Xia*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-demos.15/)\|Code |
| EMNLP Demo<br><sup>2026</sup> | <sup>`OmegaUse-SOP`</sup> | OmegaUse-SOP: SOP Engineering for Professional Computer Use from Human Demonstrations `Desktop` <br> <sup><sub>*Yixiong Xiao, Lang An, Hucheng Yang, Pinxue Ma, Yongquan Chen, Jingjia Cao, Yusai Zhao, Ting Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.02149)\|Code |
| ACL Industry<br><sup>2026</sup> | <sup>`ColorBrowserAgent`</sup> | ColorBrowserAgent: Complex Long-Horizon Browser Agent with Adaptive Knowledge Evolution `Web` <br> <sup><sub>*Jihong Wang, Jiamu Zhou, Weiming Zhang, Teng Wang, Weiwen Liu, Zhuosheng Zhang, Xingyu Lou, Weinan Zhang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-industry.46/)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`HybridCUA`</sup> | HybridCUA: Learning to Orchestrate GUI and CLI for Computer-Use Agents `Desktop` <br> <sup><sub>*Tongbo Chen, Junbo Niu, Zhengxi Lu, Niu Lian, Fei Tang, Yuchen Yan, Yike Hong, Yong Du, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.38008)\|[Code](https://github.com/ZJU-REAL/HybridCUA) |
| arXiv<br><sup>2026</sup> | <sup>`AppAgent-Claw`</sup> | AppAgent-Claw: CLI Is All You Need for GUI Automation `Mobile` <br> <sup><sub>*Zhixue Song, Zhiheng Zhang, Yi Song, Chi Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.05171)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Multi-Agent Computer Use `Desktop` <br> <sup><sub>*Jing Yu Koh, Ruslan Salakhutdinov, Daniel Fried*</sub></sup> | [Paper](https://arxiv.org/abs/2606.01533)\|[Project](https://jykoh.com/multi-agent-computer-use/) |
| arXiv<br><sup>2026</sup> | <sup>`VLAA-GUI`</sup> | VLAA-GUI: Knowing When to Stop, Recover, and Search, A Modular Framework for GUI Automation `Desktop` <br> <sup><sub>*Qijun Han, Haoqin Tu, Zijun Wang, Haoyue Dai, Yiyang Zhou, Nancy Lau, Alvaro A. Cardenas, Yuhui Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.21375)\|[Code](https://github.com/UCSC-VLAA/VLAA-GUI) |
| arXiv<br><sup>2026</sup> | <sup>`ClawGUI`</sup> | ClawGUI: A Unified Framework for Training, Evaluating, and Deploying GUI Agents `Mobile` <br> <sup><sub>*Fei Tang, Zhiqiong Lu, Boxuan Zhang, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen*</sub></sup> | [Paper](https://arxiv.org/abs/2604.11784)\|[Code](https://github.com/ZJU-REAL/ClawGUI) |
| arXiv<br><sup>2026</sup> | <sup>`mobile-use`</sup> | Do Multi-Agents Dream of Electric Screens? Achieving 100% on AndroidWorld Through Task Decomposition `Mobile` <br> <sup><sub>*Pierre-Louis Favreau, Jean-Pierre Lo, Clement Guiguet, Charles Simon-Meunier, Nicolas Dehandschoewercker, Allen G. Roush, Judah Goldfeder, Ravid Shwartz-Ziv*</sub></sup> | [Paper](https://arxiv.org/abs/2602.07787)\|[Code](https://github.com/minitap-ai/mobile-use) |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Skill`</sup> | CUA-Skill: Develop Skills for Computer Using Agent `Desktop` <br> <sup><sub>*Tianyi Chen, Yinheng Li, Michael Solodko, Sen Wang, Nan Jiang, Tingyuan Cui, Junheng Hao, Jongwoo Ko, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.21123)\|[Code](https://github.com/microsoft/cua_skill) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Symphony`</sup> | OS-Symphony: A Holistic Framework for Robust and Generalist Computer-Using Agent `Desktop` <br> <sup><sub>*Bowen Yang, Kaiming Jin, Zhenyu Wu, Zhaoyang Liu, Qiushi Sun, Zehao Li, JingJing Xie, Zhoumianze Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.07779)\|[Code](https://github.com/OS-Copilot/OS-Symphony) |
| arXiv<br><sup>2026</sup> | <sup>`ShowUI-Aloha`</sup> | ShowUI-Aloha: Human-Taught GUI Agent `Desktop` <br> <sup><sub>*Yichun Zhang, Xiangwu Guo, Yauhong Goh, Jessica Hu, Zhiheng Chen, Xin Wang, Difei Gao, Mike Zheng Shou*</sub></sup> | [Paper](https://arxiv.org/abs/2601.07181)\|[Code](https://github.com/showlab/ShowUI-Aloha) |

</details>

<details>
<summary><h3>2025</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2025</sup> | <sup>`AWM`</sup> | Agent Workflow Memory `Web` <br> <sup><sub>*Zora Zhiruo Wang, Jiayuan Mao, Daniel Fried, Graham Neubig*</sub></sup> | [Paper](https://arxiv.org/abs/2409.07429)\|[Code](https://github.com/zorazrw/agent-workflow-memory) |
| ICML<br><sup>2025</sup> | <sup>`Cradle`</sup> | Cradle: Empowering Foundation Agents Towards General Computer Control `Desktop/Game` <br> <sup><sub>*Weihao Tan, Wentao Zhang, Xinrun Xu, Haochong Xia, Ziluo Ding, Boyu Li, Bohan Zhou, Junpeng Yue, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2403.03186)\|[Code](https://github.com/BAAI-Agents/Cradle) |
| ICLR<br><sup>2025</sup> | <sup>`AgentOccam`</sup> | AgentOccam: A Simple Yet Strong Baseline for LLM-Based Web Agents `Web` <br> <sup><sub>*Ke Yang, Yao Liu, Sapana Chaudhary, Rasool Fakoor, Pratik Chaudhari, George Karypis, Huzefa Rangwala*</sub></sup> | [Paper](https://arxiv.org/abs/2410.13825)\|[Code](https://github.com/amazon-science/AgentOccam) |
| ICLR<br><sup>2025</sup> | <sup>`Agent S`</sup> | Agent S: An Open Agentic Framework that Uses Computers Like a Human `Desktop` <br> <sup><sub>*Saaket Agashe, Jiuzhou Han, Shuyu Gan, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2410.08164)\|[Code](https://github.com/simular-ai/Agent-S) |
| NAACL<br><sup>2025</sup> | <sup>`MobA`</sup> | MobA: Multifaceted Memory-Enhanced Adaptive Planning for Efficient Mobile Task Automation `Mobile` <br> <sup><sub>*Zichen Zhu, Hao Tang, Yansi Li, Dingye Liu, Hongshen Xu, Kunyao Lan, Danyang Zhang, Yixuan Jiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.13757)\|[Code](https://github.com/OpenDFM/MobA) |
| NAACL<br><sup>2025</sup> | <sup>`UFO`</sup> | UFO: A UI-Focused Agent for Windows OS Interaction `Windows` <br> <sup><sub>*Chaoyun Zhang, Liqun Li, Shilin He, Xu Zhang, Bo Qiao, Si Qin, Minghua Ma, Yu Kang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2402.07939)\|[Code](https://github.com/microsoft/UFO) |
| COLM<br><sup>2025</sup> | <sup>`Agent S2`</sup> | Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents `Desktop` <br> <sup><sub>*Saaket Agashe, Kyle Wong, Vincent Tu, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2504.00906)\|[Code](https://github.com/simular-ai/Agent-S) |
| CHI<br><sup>2025</sup> | <sup>`AppAgent`</sup> | AppAgent: Multimodal Agents as Smartphone Users `Mobile` <br> <sup><sub>*Chi Zhang, Zhao Yang, Jiaxuan Liu, Yanda Li, Yucheng Han, Xin Chen, Zebiao Huang, Bin Fu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2312.13771)\|[Code](https://github.com/TencentQQGYLab/AppAgent) |
| MobiSys<br><sup>2025</sup> | <sup>`AutoDroid-V2`</sup> | AutoDroid-V2: Boosting SLM-based GUI Agents via Code Generation `Mobile` <br> <sup><sub>*Hao Wen, Shizuo Tian, Borislav Pavlov, Wenjie Du, Yixuan Li, Ge Chang, Shanhui Zhao, Jiacheng Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.18116)\|[Code](https://github.com/MobileLLM/AutoDroid-V2) |
| TMLR<br><sup>2025</sup> | <sup>`UFO²`</sup> | UFO2: The Desktop AgentOS `Windows` <br> <sup><sub>*Chaoyun Zhang, He Huang, Chiming Ni, Jian Mu, Si Qin, Shilin He, Lu Wang, Fangkai Yang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2504.14603)\|[Code](https://github.com/microsoft/UFO) |
| arXiv<br><sup>2025</sup> | <sup>`PC-Agent`</sup> | PC-Agent: A Hierarchical Multi-Agent Collaboration Framework for Complex Task Automation on PC `Windows` <br> <sup><sub>*Haowei Liu, Xi Zhang, Haiyang Xu, Yuyang Wanyan, Junyang Wang, Ming Yan, Ji Zhang, Chunfeng Yuan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2502.14282)\|[Code](https://github.com/X-PLUG/MobileAgent) |
| arXiv<br><sup>2025</sup> | <sup>`Mobile-Agent-E`</sup> | Mobile-Agent-E: Self-Evolving Mobile Assistant for Complex Tasks `Mobile` <br> <sup><sub>*Zhenhailong Wang, Haiyang Xu, Junyang Wang, Xi Zhang, Ming Yan, Ji Zhang, Fei Huang, Heng Ji*</sub></sup> | [Paper](https://arxiv.org/abs/2501.11733)\|[Code](https://github.com/X-PLUG/MobileAgent) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2024</sup> | <sup>`Mobile-Agent-v2`</sup> | Mobile-Agent-v2: Mobile Device Operation Assistant with Effective Navigation via Multi-Agent Collaboration `Mobile` <br> <sup><sub>*Junyang Wang, Haiyang Xu, Haitao Jia, Xi Zhang, Ming Yan, Weizhou Shen, Ji Zhang, Fei Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.01014)\|[Code](https://github.com/X-PLUG/MobileAgent) |
| ICML<br><sup>2024</sup> | <sup>`SeeAct`</sup> | GPT-4V(ision) is a Generalist Web Agent, if Grounded `Web` <br> <sup><sub>*Boyuan Zheng, Boyu Gou, Jihyung Kil, Huan Sun, Yu Su*</sub></sup> | [Paper](https://arxiv.org/abs/2401.01614)\|[Code](https://github.com/OSU-NLP-Group/SeeAct) |
| ICLR<br><sup>2024</sup> | <sup>`Synapse`</sup> | Synapse: Trajectory-as-Exemplar Prompting with Memory for Computer Control `Web` <br> <sup><sub>*Longtao Zheng, Rundong Wang, Xinrun Wang, Bo An*</sub></sup> | [Paper](https://arxiv.org/abs/2306.07863)\|[Code](https://github.com/ltzheng/Synapse) |
| MobiCom<br><sup>2024</sup> | <sup>`AutoDroid`</sup> | AutoDroid: LLM-powered Task Automation in Android `Mobile` <br> <sup><sub>*Hao Wen, Yuanchun Li, Guohong Liu, Shanhui Zhao, Tao Yu, Toby Jia-Jun Li, Shiqi Jiang, Yunhao Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2308.15272)\|[Code](https://github.com/MobileLLM/AutoDroid) |
| arXiv<br><sup>2024</sup> | <sup>`--`</sup> | The Dawn of GUI Agent: A Preliminary Case Study with Claude 3.5 Computer Use `Desktop` <br> <sup><sub>*Siyuan Hu, Mingyu Ouyang, Difei Gao, Mike Zheng Shou*</sub></sup> | [Paper](https://arxiv.org/abs/2411.10323)\|[Code](https://github.com/showlab/computer_use_ootb) |
| arXiv<br><sup>2024</sup> | <sup>`AppAgent v2`</sup> | AppAgent v2: Advanced Agent for Flexible Mobile Interactions `Mobile` <br> <sup><sub>*Yanda Li, Chi Zhang, Wenjia Jiang, Wanqi Yang, Bin Fu, Pei Cheng, Xin Chen, Ling Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2408.11824)\|Code |
| arXiv<br><sup>2024</sup> | <sup>`Agent-E`</sup> | Agent-E: From Autonomous Web Navigation to Foundational Design Principles in Agentic Systems `Web` <br> <sup><sub>*Tamer Abuelsaad, Deepak Akkil, Prasenjit Dey, Ashish Jagmohan, Aditya Vempaty, Ravi Kokku*</sub></sup> | [Paper](https://arxiv.org/abs/2407.13032)\|[Code](https://github.com/EmergenceAI/Agent-E) |
| arXiv<br><sup>2024</sup> | <sup>`OS-Copilot`</sup> | OS-Copilot: Towards Generalist Computer Agents with Self-Improvement `Desktop` <br> <sup><sub>*Zhiyong Wu, Chengcheng Han, Zichen Ding, Zhenmin Weng, Zhoumianze Liu, Shunyu Yao, Tao Yu, Lingpeng Kong*</sub></sup> | [Paper](https://arxiv.org/abs/2402.07456)\|[Code](https://github.com/OS-Copilot/OS-Copilot) |
| arXiv<br><sup>2024</sup> | <sup>`Mobile-Agent`</sup> | Mobile-Agent: Autonomous Multi-Modal Mobile Device Agent with Visual Perception `Mobile` <br> <sup><sub>*Junyang Wang, Haiyang Xu, Jiabo Ye, Ming Yan, Weizhou Shen, Ji Zhang, Fei Huang, Jitao Sang*</sub></sup> | [Paper](https://arxiv.org/abs/2401.16158)\|[Code](https://github.com/X-PLUG/MobileAgent) |

</details>

<details>
<summary><h3>2023 & Earlier</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| arXiv<br><sup>2023</sup> | <sup>`MM-Navigator`</sup> | GPT-4V in Wonderland: Large Multimodal Models for Zero-Shot Smartphone GUI Navigation `Mobile` <br> <sup><sub>*An Yan, Zhengyuan Yang, Wanrong Zhu, Kevin Lin, Linjie Li, Jianfeng Wang, Jianwei Yang, Yiwu Zhong, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2311.07562)\|[Code](https://github.com/zzxslp/MM-Navigator) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="world-models">🌍 World Models & Planning</h2></summary>

> Model-based planning, GUI world models (next-screen / state-transition prediction), test-time search and lookahead for GUI agents.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((World Models & Planning))
    Pixel World Models
      MobileDreamer
      AutoGUIWorld
    Code-rendered World Models
      Code2World
      gWorld
      AppDeltaWorld
    Text & Structured World Models
      WMA
      WebDreamer
      WebWorld
      MKD2World
    Latent & Discriminative World Models
      LGWM
      Latent World Action Model
      Discriminative World Models
    World Models for Training
      DynaWeb
      CoMAP
      WM-R1
      MIRAGE
    Search & Test-time Scaling
      Tree Search
      Agent Alpha
      CATTS
      GAIA
    Analysis & Benchmarks
      GUI-CC
      StateAliasBench
      Decision Value of GUI World Models
      RAG-PJ
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2026</sup> | <sup>`gWorld`</sup> | Generative Visual Code Mobile World Models `Mobile` <br> <sup><sub>*Woosung Koh, Sungjun Han, Segyu Lee, Se-Young Yun, Jamin Shin*</sub></sup> | [Paper](https://arxiv.org/abs/2602.01576)\|[Code](https://github.com/trillion-labs/gWorld) |
| ECCV<br><sup>2026</sup> | <sup>`GAIA`</sup> | GAIA: A Data Flywheel System for Training GUI Test-Time Scaling Critic Models `Mobile` <br> <sup><sub>*Shaokang Wang, Pei Fu, Ruoceng Zhang, Shaojie Zhang, Xiuwen Xi, Jiahui Yang, Bin Qin, Ying Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.18197)\|[Code](https://github.com/SeerRay-Lab/GAIA) |
| EMNLP<br><sup>2026</sup> | <sup>`CoMAP`</sup> | CoMAP: Co-Evolving World Models and Agent Policies for LLM Agents `Web` <br> <sup><sub>*Youwei Liu, Jian Wang, Hanlin Wang, Wenjie Li*</sub></sup> | [Paper](https://arxiv.org/abs/2606.02372)\|[Code](https://github.com/loyiv/CoMAP) |
| EMNLP<br><sup>2026</sup> | <sup>`MobileWorldBench`</sup> | MobileWorldBench: Towards Semantic World Modeling For Mobile Agents `Mobile` <sub>![MobileWorldBench](https://img.shields.io/badge/MobileWorldBench-grey)</sub> <br> <sup><sub>*Shufan Li, Konstantinos Kallidromitis, Akash Gokul, Yusuke Kato, Kazuki Kozuka, Aditya Grover*</sub></sup> | [Paper](https://arxiv.org/abs/2512.14014)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`GUI-CC`</sup> | GUI-CC: Benchmarking Contextual Consistency of GUI World Models as Agent Environments `Cross-platform` <sub>![GUI-CC](https://img.shields.io/badge/GUI--CC-grey)</sub> <br> <sup><sub>*Lin Fu, Zheyuan Yang, Tianhui Zhang, Jinbiao Wei, Guo Gan, Boxu Liu, Yilun Zhao, Yu Rong*</sub></sup> | [Paper](https://arxiv.org/abs/2609.00048)\|[Code](https://github.com/Fu-Fu-Fu-Fu/GUI-CC) |
| arXiv<br><sup>2026</sup> | <sup>`MKD2World`</sup> | MKD2World: A Typed Spatial MarkDown World Model For Web Agents `Web` <br> <sup><sub>*Zhihao Nan, Sifan Zhou, Yiming Cheng, Jinkai Zheng, Zheng Zhu, Si Shi, Ming Li, Fei Yu*</sub></sup> | [Paper](https://arxiv.org/abs/2611.06544)\|[Code](https://github.com/OmniAI-Lab-CUHKSZ/MKD2World) |
| arXiv<br><sup>2026</sup> | <sup>`RAG-PJ`</sup> | Computer-Use Agents Gain Little Benefit from a World Model When Conditioned on Tutorials `Desktop` <br> <sup><sub>*Anh Nguyen, Tianyi Xu, Phat Tran, Harry Yu, Huazheng Wang, Stefan Lee*</sub></sup> | [Paper](https://arxiv.org/abs/2611.04073)\|[Code](https://github.com/realjoenguyen/RAGPJ-official) |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Beyond Next-Screen Prediction: The Decision Value of GUI World Models `Cross-platform` <br> <sup><sub>*Sizhe Tang, Hanhan Zhou, Jeffrey Svajlenko, Rashmi Gangadharaiah*</sub></sup> | [Paper](https://arxiv.org/abs/2610.24372)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Latent World Action Model for GUI Agents `Cross-platform` <br> <sup><sub>*Seungjun Yu, Hojun Choi, Seojeong Park, Jaeyo Shin, Hyunjung Shim*</sub></sup> | [Paper](https://arxiv.org/abs/2610.14228)\|[Code](https://github.com/sjyu001/latent2world) |
| arXiv<br><sup>2026</sup> | <sup>`LGWM`</sup> | Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents `Cross-platform` <br> <sup><sub>*Jiaming Zhang, Xuan Wang, Fuyao Zhang, Yang Cao, Lingjuan Lyu, Wei Yang Bryan Lim*</sub></sup> | [Paper](https://arxiv.org/abs/2610.11942)\|[Code](https://github.com/jiamingzhang94/lgwm) |
| arXiv<br><sup>2026</sup> | <sup>`AutoGUIWorld`</sup> | AutoGUIWorld: Image Generators as Visual World Models for GUI Agent `Cross-platform` <br> <sup><sub>*Cheng Yang, Yifan Wu, Yutao Huang, Zhaohua Zhang, Beiduo Chen, Muxi Chen, Chenchen Zhao, Hexuan Deng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.01215)\|[Code](https://github.com/ImYangC7/AutoGUIWorld) |
| arXiv<br><sup>2026</sup> | <sup>`StateAliasBench`</sup> | The GUI Is Not the State: Diagnosing State Aliasing in GUI World Models `Cross-platform` <sub>![StateAliasBench](https://img.shields.io/badge/StateAliasBench-grey)</sub> <br> <sup><sub>*Dongsheng Liu, Chao Jin, Wenkui Yang, Hejin Wang, Junwei Yang, Zeren Zhang, Ziwei Chen, Huaibo Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.32679)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Discriminative World Models for Web Agents `Web` <br> <sup><sub>*Kelvin Li, Dhruv Pendharkar, Anish Pahilajani, Chuyi Shang, Leon Oks, Leonid Karlinsky, Rogerio Feris, Trevor Darrell, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.02885)\|[Project](https://dhruvpendharkar.github.io/dwm/) |
| arXiv<br><sup>2026</sup> | <sup>`WM-R1`</sup> | WM-R1: Training GUI Agents to Reason and leverage World Models with Reinforcement Learning `Mobile` <br> <sup><sub>*Yu Han, Tianwen Qian*</sub></sup> | [Paper](https://arxiv.org/abs/2608.27508)\|[Code](https://github.com/genalyu/WM-R1) |
| arXiv<br><sup>2026</sup> | <sup>`AppDeltaWorld`</sup> | AppDeltaWorld: Transition-Grounded Delta Code World Model for Mobile GUI Agents `Mobile` <br> <sup><sub>*Weikai Xu, Yunren Feng, Haoxiang Lei, Kun Huang, Yuxuan Liu, Kang Zhao, Xiaolin Hu, Shuo Shang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.05891)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`MIRAGE`</sup> | MIRAGE: Mobile Agents with Implicit Reasoning and Generative World Models `Mobile` <br> <sup><sub>*Zhichao Yang, Yuanze Hu, Haojie Hao, Longkun Hao, Dongshuo Huang, Hongyu Lin, Gen Li, Lanqing Hong, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.04627)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | How Mobile World Model Guides GUI Agents? `Mobile` <br> <sup><sub>*Weikai Xu, Kun Huang, Yunren Feng, Jiaxing Li, Yuhan Chen, Yuxuan Liu, Zhizheng Jiang, Heng Qu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.10347)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`WebWorld`</sup> | WebWorld: A Large-Scale World Model for Web Agent Training `Web` <br> <sup><sub>*Zikai Xiao, Jianhong Tu, Chuhang Zou, Yuxin Zuo, Zhi Li, Peng Wang, Bowen Yu, Fei Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.14721)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`CATTS`</sup> | Agentic Test-Time Scaling for WebAgents `Web` <br> <sup><sub>*Nicholas Lee, Lutfi Eren Erdogan, Chris Joseph John, Surya Krishnapillai, Michael W. Mahoney, Kurt Keutzer, Amir Gholami*</sub></sup> | [Paper](https://arxiv.org/abs/2602.12276)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`Code2World`</sup> | Code2World: A GUI World Model via Renderable Code Generation `Mobile` <br> <sup><sub>*Yuhao Zheng, Li'an Zhong, Yi Wang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Linyuan Lv, Philip Torr, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.09856)\|[Code](https://github.com/AMAP-ML/Code2World) |
| arXiv<br><sup>2026</sup> | <sup>`Agent Alpha`</sup> | Agent Alpha: Tree Search Unifying Generation, Exploration and Evaluation for Computer-Use Agents `Desktop` <br> <sup><sub>*Sizhe Tang, Rongqian Chen, Tian Lan*</sub></sup> | [Paper](https://arxiv.org/abs/2602.02995)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`DynaWeb`</sup> | DynaWeb: Model-Based Reinforcement Learning of Web Agents `Web` <br> <sup><sub>*Hang Ding, Peidong Liu, Junqiao Wang, Ziwei Ji, Meng Cao, Rongzhao Zhang, Lynn Ai, Eric Yang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.22149)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`MobileDreamer`</sup> | MobileDreamer: Generative Sketch World Model for GUI Agent `Mobile` <br> <sup><sub>*Yilin Cao, Yufeng Zhong, Zhixiong Zeng, Siran Dai, Liming Zheng, Jing Huang, Haibo Qiu, Peng Shi, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.04035)\|Code |

</details>

<details>
<summary><h3>2025 & Earlier</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2025</sup> | <sup>`WMA`</sup> | Web Agents with World Models: Learning and Leveraging Environment Dynamics in Web Navigation `Web` <br> <sup><sub>*Hyungjoo Chae, Namyoung Kim, Kai Tzu-iunn Ong, Minju Gwak, Gwanwoo Song, Jihoon Kim, Sunghwan Kim, Dongha Lee, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.13232)\|[Code](https://github.com/kyle8581/WMA-Agents) |
| TMLR<br><sup>2025</sup> | <sup>`WebDreamer`</sup> | Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents `Web` <br> <sup><sub>*Yu Gu, Kai Zhang, Yuting Ning, Boyuan Zheng, Boyu Gou, Tianci Xue, Cheng Chang, Sanjari Srivastava, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.06559)\|[Code](https://github.com/OSU-NLP-Group/WebDreamer) |
| TMLR<br><sup>2025</sup> | <sup>`Tree Search`</sup> | Tree Search for Language Model Agents `Web` <br> <sup><sub>*Jing Yu Koh, Stephen McAleer, Daniel Fried, Ruslan Salakhutdinov*</sub></sup> | [Paper](https://arxiv.org/abs/2407.01476)\|[Code](https://github.com/kohjingyu/search-agents) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="reinforcement-learning">🏋️ Reinforcement Learning & Self-Evolution</h2></summary>

> Offline / online RL, R1-style reinforcement fine-tuning, reward modelling and self-improvement.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((RL & Self-Evolution))
    R1-style Reinforcement Fine-tuning
      UI-R1
      GUI-R1
      InfiGUI-R1
      GUI-G1 · GUI-G²
      SE-GUI
      UI-AGILE
    Online Multi-turn RL
      DigiRL
      WebRL
      ARPO
      MobileGUI-RL
      SCALECUA
      OpenWebRL · AsyncWebRL
    Value & Credit Assignment
      Digi-Q
      Agent Q
      ICA
      SOLAR-RL
    Reward Models & Verifiers
      ProRe
      WebArbiter
      OS-Themis
      VeriCUA · VAGEN
      ExeVRM
      OSReward
    Self-Evolution & Continual Learning
      UI-Genie
      ZeroGUI
      UI-Voyager
      UI-Mem
      CGL · Continual GUI Agents
    Scalable Training Systems
      DistRL
      RLAnything
      Android Coach
      GUI-SD-v2
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`MiRA`</sup> | A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents `Web` <br> <sup><sub>*Taiyi Wang, Sian Gooding, Florian Hartmann, Oriana Riva, Edward Grefenstette*</sub></sup> | [Paper](https://arxiv.org/abs/2611.39550)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`ACuRL`</sup> | Autonomous Continual Learning for Environment Adaptation of Computer-Use Agents `Desktop` <br> <sup><sub>*Tianci Xue, Zeyi Liao, Tianneng Shi, Zilu Wang, Kai Zhang, Dawn Song, Yu Su, Huan Sun*</sub></sup> | [Paper](https://arxiv.org/abs/2602.10356)\|[Code](https://github.com/OSU-NLP-Group/ACuRL) |
| NeurIPS<br><sup>2026</sup> | <sup>`CLIFT`</sup> | CLIFT: Conformal Self-Verification for Web Agent Training and Test-Time Scaling `Web` <br> <sup><sub>*Yifan Zhang, Yutong Dai, Viraj Prabhu, Zhiyuan Hu, Ran Xu, Zeyuan Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2610.06829)\|[Project](https://huggingface.co/spaces/CoderDoge/CLIFT) |
| ICML<br><sup>2026</sup> | <sup>`Faithful-Agent`</sup> | Faithful Mobile GUI Agents with Guided Advantage Estimator `Mobile` <br> <sup><sub>*Haowen Hu, Pengzhou Cheng, Zheng Wu, Lingzhong Dong, Gongshen Liu, Zhuosheng Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2605.01208)\|[Code](https://github.com/Dreamer777hhw/Faithful-Agent) |
| ICML<br><sup>2026</sup> | <sup>`SEAgent`</sup> | SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience `Desktop` <br> <sup><sub>*Zeyi Sun, Ziyu Liu, Yuhang Zang, Yuhang Cao, Xiaoyi Dong, Tong Wu, Dahua Lin, Jiaqi Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2508.04700)\|[Code](https://github.com/SunzeY/SEAgent) |
| ICML<br><sup>2026</sup> | <sup>`CUARewardBench`</sup> | CUARewardBench: A Benchmark for Evaluating Reward Models for Computer-Using Agents `Desktop` <sub>![CUARewardBench](https://img.shields.io/badge/CUARewardBench-grey)</sub> <br> <sup><sub>*Haojia Lin, Xiaoyu Tan, Yulei Qin, Zihan Xu, Yuchen Shi, Zongyi Li, Gang Li, Shaofei Cai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2510.18596)\|[Code](https://github.com/Tencent/CUARewardBench) |
| ICLR<br><sup>2026</sup> | <sup>`WebArbiter`</sup> | WebArbiter: A Principle-Guided Reasoning Process Reward Model for Web Agents `Web` <br> <sup><sub>*Yao Zhang, Shijie Tang, Zeyu Li, Zhen Han, Volker Tresp*</sub></sup> | [Paper](https://arxiv.org/abs/2601.21872)\|[Code](https://github.com/yaoz720/GroundedPRM) |
| ICLR<br><sup>2026</sup> | <sup>`ProRe`</sup> | ProRe: A Proactive Reward System for GUI Agents via Reasoner-Actor Collaboration `Mobile` <br> <sup><sub>*Gaole Dai, Shiqi Jiang, Ting Cao, Yuqing Yang, Yuanchun Li, Rui Tan, Mo Li, Lili Qiu*</sub></sup> | [Paper](https://arxiv.org/abs/2509.21823)\|[Code](https://github.com/V-Droid-Agent/ProRe) |
| ICLR<br><sup>2026</sup> | <sup>`SGV`</sup> | Let's Think in Two Steps: Mitigating Agreement Bias in MLLMs with Self-Grounded Verification `Cross-platform` <br> <sup><sub>*Moises Andrade, Joonhyuk Cha, Brandon Ho, Vriksha Srihari, Karmesh Yadav, Zsolt Kira*</sub></sup> | [Paper](https://arxiv.org/abs/2507.11662)\|[Project](https://mshalimay.github.io/agreement-bias-sgv/) |
| CVPR<br><sup>2026</sup> | <sup>`--`</sup> | Training High-Level Schedulers with Execution-Feedback Reinforcement Learning for Long-Horizon GUI Automation `Mobile` <br> <sup><sub>*Zehao Deng, Tianjie Ju, Zheng Wu, Zhuosheng Zhang, Gongshen Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2511.22235)\|[Code](https://github.com/hehehahi4/CES) |
| CVPR<br><sup>2026</sup> | <sup>`UI-AGILE`</sup> | UI-AGILE: Advancing GUI Agents with Effective Reinforcement Learning and Precise Inference-Time Grounding `Cross-platform` <br> <sup><sub>*Shuquan Lian, Yuhang Wu, Jia Ma, Yifan Ding, Zihan Song, Bingqi Chen, Xiawu Zheng, Hui Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.22025)\|[Code](https://github.com/KDEGroup/UI-AGILE) |
| ECCV<br><sup>2026</sup> | <sup>`WebLearner`</sup> | Guiding the Blind: Generalizing GUI Agents to Unseen Websites via Multimodal Tutorials `Web` <sub>![WebOne](https://img.shields.io/badge/WebOne-grey)</sub> <br> <sup><sub>*Xinwei Long, Kai Tian, Peng Xu, Weibo Gao, Yihua Shao, Guoli Jia, Haozhe Geng, Sa Yang, et al.*</sub></sup> | [Paper](https://eccv.ecva.net/virtual/2026/poster/4245)\|Code |
| ECCV<br><sup>2026</sup> | <sup>`VisCritic`</sup> | VisCritic: Visual State Comparison as Process Reward for GUI Agents <br> <sup><sub>*Jiachen Qian*</sub></sup> | [Paper](https://arxiv.org/abs/2606.24525)\|Code |
| ACL<br><sup>2026</sup> | <sup>`EMPO`</sup> | Experience-driven Multi-turn Reinforcement Learning for GUI Agents `Mobile` <br> <sup><sub>*Zhengxi Lu, Jiabo Ye, Fei Tang, Yongliang Shen, Haiyang Xu, Ziwei Zheng, Weiming Lu, Ming Yan, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.428/)\|Code |
| ACL<br><sup>2026</sup> | <sup>`BEPA`</sup> | From Off-Policy to On-Policy: Enhancing GUI Agents via Bi-level Expert-to-Policy Assimilation `Desktop` <br> <sup><sub>*Zezhou Wang, Ziyun Zhang, Xiaoyi Zhang, Zhuzhong Qian, Yan Lu*</sub></sup> | [Paper](https://arxiv.org/abs/2601.05787)\|Code |
| ACL<br><sup>2026</sup> | <sup>`Mobile-R1`</sup> | Mobile-R1: Towards Interactive Capability for VLM-Based Mobile Agent via Systematic Training `Mobile` <br> <sup><sub>*Jihao Gu, Qihang Ai, Yingyao Wang, Pi Bu, Jingxuan Xing, Yue Cao, Zekun Zhu, Wei Jiang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1422/)\|[Project](https://mobile-r1.github.io/Mobile-R1) |
| ACL<br><sup>2026</sup> | <sup>`InquireMobile`</sup> | InquireMobile: Teaching VLM-based Mobile Agent to Request Human Assistance via Reinforcement Fine-Tuning `Mobile` <br> <sup><sub>*Qihang Ai, Pi Bu, Yue Cao, Yingyao Wang, Jihao Gu, Jingxuan Xing, Zekun Zhu, Wei Jiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2508.19679)\|[Project](https://bit-aqh.github.io/InquireMobile/homepage) |
| EMNLP<br><sup>2026</sup> | <sup>`GSAR`</sup> | GSAR: Goal-State-Anchor Rewards for Mobile GUI Agents with Self-Evolving Data Synthesis `Mobile` <br> <sup><sub>*Long Zhang, Yuhan Chen, Chaoran Zhang, Wanxia Cao, Kun Huang, Pengzhi Gao, Wei Liu, Jian Luan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.22847)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`ICA`</sup> | ICA: Information-Aware Credit Assignment for Visually Grounded Long-Horizon Information-Seeking Agents `Web` <br> <sup><sub>*Cong Pang, Xuyu Feng, Yujie Yi, Jiaqi Su, Zixuan Chen, Jiawei Hong, Tiankuo Yao, Nang Yuan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.10863)\|[Code](https://github.com/pc-inno/ICA_MM_deepsearch) |
| EMNLP<br><sup>2026</sup> | <sup>`PAGE`</sup> | PAGE: Progress-Aware Reinforcement Learning with Hierarchical Advantage for Long-Horizon GUI Agents <br> <sup><sub>*Qingliang Zhang, Yongqian Sun, Yuanhong Cai, Xiaohui Nie, JiaJu Wang, Yu Luo, Jiamin Jiang, Zhekang Chen, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.915/)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`GUI-PRA`</sup> | GUI-PRA: Process Reward Agents for GUI Tasks `Mobile` <br> <sup><sub>*Tao Xiong, Xueyu Hu, Yurun Chen, Yuhang Liu, Changqiao Wu, Pengzhi Gao, Wei Liu, Jian Luan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.23263)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`DART`</sup> | Fully Decoupled Reinforcement Learning with Adaptive Data Curation for GUI Agents `Desktop` <br> <sup><sub>*Pengxiang Li, Zechenhu, Zirui Shang, Jingrong Wu, Yang Liu, Hui Liu, Zhi Gao, Chenrui Shi, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.1654/)\|[Project](https://dart-gui-anonymous.github.io) |
| AAAI<br><sup>2026</sup> | <sup>`GUI-G²`</sup> | GUI-G$^2$: Gaussian Reward Modeling for GUI Grounding `Grounding` <br> <sup><sub>*Fei Tang, Zhangxuan Gu, Zhengxi Lu, Xuyang Liu, Shuheng Shen, Changhua Meng, Wen Wang, Wenqi Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.15846)\|[Code](https://github.com/zju-real/GUI-G2) |
| AAAI<br><sup>2026</sup> | <sup>`UI-R1`</sup> | UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning `Mobile` <br> <sup><sub>*Zhengxi Lu, Yuxiang Chai, Yaxuan Guo, Xi Yin, Liang Liu, Hao Wang, Han Xiao, Shuai Ren, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2503.21620)\|[Code](https://github.com/lll6gg/UI-R1) |
| COLM<br><sup>2026</sup> | <sup>`Universal Verifier`</sup> | The Art of Building Verifiers for Computer Use Agents `Web` <sub>![CUAVerifierBench](https://img.shields.io/badge/CUAVerifierBench-grey)</sub> <br> <sup><sub>*Corby Rosset, Pratyusha Sharma, Andrew Zhao, Miguel Gonzalez Fernandez, Ahmed H Awadallah*</sub></sup> | [Paper](https://arxiv.org/abs/2604.06240)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`SOLAR-RL`</sup> | SOLAR-RL: Semi-Online Long-horizon Assignment Reinforcement Learning `Mobile` <br> <sup><sub>*Jichao Wang, Liuyang Bian, Yufeng Zhou, Han Xiao, Yue Pan, Guozhi Wang, Hao Wang, Zhaoxiong Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.22558)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`STEP`</sup> | STEP: Success-Rate-Aware Trajectory-Efficient Policy Optimization `Cross-platform` <br> <sup><sub>*Yuhan Chen, Yuxuan Liu, Long Zhang, Pengzhi Gao, Jian Luan, Wei Liu*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1532/)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | When and What to Teach: Budget-Aware Online Adaptation for Web Agents `Web` <br> <sup><sub>*Jianwei Zhang, Sihan Cao, Pengcheng Zheng, Ya Wen, Pei Ke, Kuien Liu, Shen Gao, Wei Dong, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.05513)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`SGCD`</sup> | Skill-Guided Continuation Distillation for GUI Agents `Desktop` <br> <sup><sub>*Zhimin Fan, Hongwei Yu, Yeqing Shen, Haolong Yan, Guozhen Peng, Tianhao Peng, Yudong Zhang, Xiaowen Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.18890)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`HIVIG`</sup> | A History-Aware Visually Grounded Critic for Computer Use Agents `Desktop` <br> <sup><sub>*Jaewoo Lee, Zaid Khan, Archiki Prasad, Justin Chen, Supriyo Chakraborty, Kartik Balasubramaniam, Sambit Sahu, Elias Stengel-Eskin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.11078)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`VeriCUA`</sup> | VeriCUA: Learning Proactive Verification for Reliable GUI Agent Rewards `Cross-platform` <br> <sup><sub>*Zhizhou Wang, Yaxi Lu, Zhong Zhang, Zikun Hu, Xin Cong, Yankai Lin, Fangming Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2610.26469)\|[Code](https://github.com/Jeffjeno/VeriCUA) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-SD-v2`</sup> | Learn How to Act from Your Own Interactions: On-Policy Self-Distillation for GUI Agents `Cross-platform` <br> <sup><sub>*Yan Zhang, Daiqing Wu, Huawen Shen, Liang Li, Gang Cao, Zhi Gong, Wei Dai, Xiaode Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.27307)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`OSReward`</sup> | OSReward: Instituting Standardized Evaluation for Cross-Platform Computer-Use Reward Models `Cross-platform` <sub>![OSReward](https://img.shields.io/badge/OSReward-grey)</sub> <br> <sup><sub>*Qiushi Sun, Kanzhi Cheng, Yian Wang, Bowen Yang, Hang Yan, Liheng Chen, Fangzhi Xu, Zichen Ding, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.28609)\|[Code](https://github.com/OS-Copilot/OSReward) |
| arXiv<br><sup>2026</sup> | <sup>`SeekJudge`</sup> | SeekJudge: A Practical Reward Framework for Reinforcement Learning in Computer-Use Agents `Desktop` <br> <sup><sub>*Yang Wan, Zhenhao Zhang, Jierui Wang, Xiangxin Zhou, Linchao Zhu*</sub></sup> | [Paper](https://arxiv.org/abs/2607.23263)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`SCALECUA`</sup> | SCALECUA: Scaling Computer Use Agents with Verifiable Task Synthesis and Efficient Online RL `Desktop` <br> <sup><sub>*Bowen Lv, Xiao Liu, Yanyu Ren, Hanyu Lai, Bohao Jing, Hanchen Zhang, Yanxiao Zhao, Shuntian Yao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.11185)\|[Code](https://github.com/THUDM/SCALE-CUA) |
| arXiv<br><sup>2026</sup> | <sup>`AsyncWebRL`</sup> | AsyncWebRL: Efficient Asynchronous Reinforcement Learning for Multi-Step Visual Web Agents `Web` <br> <sup><sub>*Hao Bai, Rui Yang, Chenlu Ye, Spencer Whitehead, Aviral Kumar, Tong Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.05597)\|[Code](https://github.com/microsoft/webgym) |
| arXiv<br><sup>2026</sup> | <sup>`OpenWebRL`</sup> | OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web Agents `Web` <br> <sup><sub>*Rui Yang, Qianhui Wu, Yuxi Chen, Hao Bai, Wenlin Yao, Hao Cheng, Baolin Peng, Huan Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.02031)\|[Code](https://github.com/OpenWebRL/OpenWebRL) |
| arXiv<br><sup>2026</sup> | <sup>`PRO-CUA`</sup> | PRO-CUA: Process-Reward Optimization for Computer Use Agents `Desktop` <br> <sup><sub>*Yifei He, Rui Yang, Hao Bai, Tong Zhang, Han Zhao*</sub></sup> | [Paper](https://arxiv.org/abs/2605.29119)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Copilot`</sup> | UI-Copilot: Advancing Long-Horizon GUI Automation via Tool-Integrated Policy Optimization `Desktop` <br> <sup><sub>*Zhengxi Lu, Fei Tang, Guangyi Liu, Kaitao Song, Xu Tan, Jin Ma, Wenqi Zhang, Weiming Lu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.13822)\|[Code](https://github.com/ZJU-REAL/UI-Copilot) |
| arXiv<br><sup>2026</sup> | <sup>`Android Coach`</sup> | Android Coach: Improve Online Agentic Training Efficiency with Single State Multiple Actions `Mobile` <br> <sup><sub>*Guo Gan, Yuxuan Ding, Cong Chen, Yuwei Ren, Yin Huang, Hong Zhou*</sub></sup> | [Paper](https://arxiv.org/abs/2604.07277)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Voyager`</sup> | UI-Voyager: A Self-Evolving GUI Agent Learning via Failed Experience `Mobile` <br> <sup><sub>*Zichuan Lin, Feiyu Liu, Yijun Yang, Jiafei Lyu, Yiming Gao, Yicheng Liu, Zhicong Lu, Yangbin Yu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.24533)\|[Code](https://github.com/ui-voyager/UI-Voyager) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Themis`</sup> | OS-Themis: A Scalable Critic Framework for Generalist GUI Rewards `Cross-platform` <br> <sup><sub>*Zehao Li, Zhenyu Wu, Yibo Zhao, Bowen Yang, Jingjing Xie, Zhaoyang Liu, Zhoumianze Liu, Kaiming Jin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.19191)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`ExeVRM`</sup> | Video-Based Reward Modeling for Computer-Use Agents `Desktop` <sub>![ExeVR-53k](https://img.shields.io/badge/ExeVR--53k-grey)</sub> <br> <sup><sub>*Linxin Song, Jieyu Zhang, Huanxin Sheng, Taiwei Shi, Gupta Rahul, Yang Liu, Ranjay Krishna, Jian Kang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.10178)\|[Code](https://github.com/limenlp/ExeVRM) |
| arXiv<br><sup>2026</sup> | <sup>`AndroidWorld-Gen`</sup> | How Far Does Online RL Generalize in Mobile GUI Agents? A Controlled Study with AndroidWorld-Generalization `Mobile` <sub>![AndroidWorld-Generalization](https://img.shields.io/badge/AndroidWorld--Generalization-grey)</sub> <br> <sup><sub>*Li Gu, Zihuan Jiang, Zhixiang Chi, Huan Liu, Ziqiang Wang, Yuanhao Yu, Linqiang Guo, Yang Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2603.07432)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`CGL`</sup> | CGL: Advancing Continual GUI Learning via Reinforcement Fine-Tuning `Mobile` <br> <sup><sub>*Zhenquan Yao, Zitong Huang, Yihan Zeng, Jianhua Han, Hang Xu, Chun-Mei Feng, Jianwei Ma, Wangmeng Zuo*</sub></sup> | [Paper](https://arxiv.org/abs/2603.02951)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Mem`</sup> | UI-Mem: Self-Evolving Experience Memory for Online Reinforcement Learning in Mobile GUI Agents `Mobile` <br> <sup><sub>*Han Xiao, Guozhi Wang, Hao Wang, Shilong Liu, Yuxiang Chai, Yue Pan, Yufeng Zhou, Xiaoxin Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.05832)\|[Project](https://ui-mem.github.io) |
| arXiv<br><sup>2026</sup> | <sup>`RLAnything`</sup> | RLAnything: Forge Environment, Policy, and Reward Model in Completely Dynamic RL System `Cross-platform` <br> <sup><sub>*Yinjie Wang, Tianbao Xie, Ke Shen, Mengdi Wang, Ling Yang*</sub></sup> | [Paper](https://arxiv.org/abs/2602.02488)\|[Code](https://github.com/Gen-Verse/Open-AgentRL) |
| arXiv<br><sup>2026</sup> | <sup>`VAGEN`</sup> | Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction `Cross-platform` <br> <sup><sub>*Chaoqun Cui, Jing Huang, Shijing Wang, Liming Zheng, Qingchao Kong, Zhixiong Zeng*</sub></sup> | [Paper](https://arxiv.org/abs/2602.00575)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`Continual GUI Agents`</sup> | Continual GUI Agents `Cross-platform` <br> <sup><sub>*Ziwei Liu, Borui Kang, Hangjie Yuan, Zixiang Zhao, Wei Li, Yifan Zhu, Tao Feng*</sub></sup> | [Paper](https://arxiv.org/abs/2601.20732)\|[Code](https://github.com/xavierliu34/GUI-AiF) |
| arXiv<br><sup>2026</sup> | <sup>`MagicGUI-RMS`</sup> | MagicGUI-RMS: A Multi-Agent Reward Model System for Self-Evolving GUI Agents via Automated Feedback Reflux `Mobile` <br> <sup><sub>*Zecheng Li, Zhihui Cao, Wenke Huang, Yudong Zhang, Keying Qi, Rui Wang, Zeyu Zheng, Jian Zhao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.13060)\|Code |

</details>

<details>
<summary><h3>2025</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`UI-Genie`</sup> | UI-Genie: A Self-Improving Approach for Iteratively Boosting MLLM-based Mobile GUI Agents `Mobile` <br> <sup><sub>*Han Xiao, Guozhi Wang, Yuxiang Chai, Zimu Lu, Weifeng Lin, Hao He, Lue Fan, Liuyang Bian, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2505.21496)\|[Code](https://github.com/Euphoria16/UI-Genie) |
| NeurIPS<br><sup>2025</sup> | <sup>`GUI-G1`</sup> | GUI-G1: Understanding R1-Zero-Like Training for Visual Grounding in GUI Agents `Grounding` <br> <sup><sub>*Yuqi Zhou, Sunhao Dai, Shuai Wang, Kaiwen Zhou, Qinglin Jia, Jun Xu*</sub></sup> | [Paper](https://arxiv.org/abs/2505.15810)\|[Code](https://github.com/Yuqi-Zhou/GUI-G1) |
| NeurIPS<br><sup>2025</sup> | <sup>`SE-GUI`</sup> | Enhancing Visual Grounding for GUI Agents via Self-Evolutionary Reinforcement Learning `Grounding` <br> <sup><sub>*Xinbin Yuan, Jian Zhang, Kaixin Li, Zhuoxuan Cai, Lujian Yao, Jie Chen, Enguang Wang, Qibin Hou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2505.12370)\|[Code](https://github.com/YXB-NKU/SE-GUI) |
| ICLR<br><sup>2025</sup> | <sup>`WebRL`</sup> | WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning `Web` <br> <sup><sub>*Zehan Qi, Xiao Liu, Iat Long Iong, Hanyu Lai, Xueqiao Sun, Wenyi Zhao, Yu Yang, Xinyue Yang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2411.02337)\|[Code](https://github.com/THUDM/WebRL) |
| ICLR<br><sup>2025</sup> | <sup>`DistRL`</sup> | DistRL: An Asynchronous Distributed Reinforcement Learning Framework for On-Device Control Agents `Mobile` <br> <sup><sub>*Taiyi Wang, Zhihao Wu, Jianheng Liu, Jianye Hao, Jun Wang, Kun Shao*</sub></sup> | [Paper](https://arxiv.org/abs/2410.14803)\|Code |
| arXiv<br><sup>2025</sup> | <sup>`MobileGUI-RL`</sup> | MobileGUI-RL: Advancing Mobile GUI Agent through Reinforcement Learning in Online Environment `Mobile` <br> <sup><sub>*Yucheng Shi, Wenhao Yu, Zaitang Li, Yonglin Wang, Hongming Zhang, Ninghao Liu, Haitao Mi, Dong Yu*</sub></sup> | [Paper](https://arxiv.org/abs/2507.05720)\|Code |
| arXiv<br><sup>2025</sup> | <sup>`GUI-Reflection`</sup> | GUI-Reflection: Empowering Multimodal GUI Models with Self-Reflection Behavior `Mobile` <br> <sup><sub>*Penghao Wu, Shengnan Ma, Bo Wang, Jiaheng Yu, Lewei Lu, Ziwei Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2506.08012)\|[Code](https://github.com/penghao-wu/GUI_Reflection) |
| arXiv<br><sup>2025</sup> | <sup>`ZeroGUI`</sup> | ZeroGUI: Automating Online GUI Learning at Zero Human Cost `Desktop/Mobile` <br> <sup><sub>*Chenyu Yang, Shiqian Su, Shi Liu, Xuan Dong, Yue Yu, Weijie Su, Xuehui Wang, Zhaoyang Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2505.23762)\|[Code](https://github.com/OpenGVLab/ZeroGUI) |
| arXiv<br><sup>2025</sup> | <sup>`ARPO`</sup> | ARPO:End-to-End Policy Optimization for GUI Agents with Experience Replay `Desktop` <br> <sup><sub>*Fanbin Lu, Zhisheng Zhong, Shu Liu, Chi-Wing Fu, Jiaya Jia*</sub></sup> | [Paper](https://arxiv.org/abs/2505.16282)\|[Code](https://github.com/dvlab-research/ARPO) |
| arXiv<br><sup>2025</sup> | <sup>`InfiGUI-R1`</sup> | InfiGUI-R1: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners `Cross-platform` <br> <sup><sub>*Yuhang Liu, Pengxiang Li, Congkai Xie, Xavier Hu, Xiaotian Han, Shengyu Zhang, Hongxia Yang, Fei Wu*</sub></sup> | [Paper](https://arxiv.org/abs/2504.14239)\|[Code](https://github.com/Reallm-Labs/InfiGUI-R1) |
| arXiv<br><sup>2025</sup> | <sup>`GUI-R1`</sup> | GUI-R1 : A Generalist R1-Style Vision-Language Action Model For GUI Agents `Cross-platform` <br> <sup><sub>*Run Luo, Lu Wang, Wanwei He, Longze Chen, Jiaming Li, Xiaobo Xia*</sub></sup> | [Paper](https://arxiv.org/abs/2504.10458)\|[Code](https://github.com/ritzz-ai/GUI-R1) |
| arXiv<br><sup>2025</sup> | <sup>`Digi-Q`</sup> | Digi-Q: Learning Q-Value Functions for Training Device-Control Agents `Mobile` <br> <sup><sub>*Hao Bai, Yifei Zhou, Li Erran Li, Sergey Levine, Aviral Kumar*</sub></sup> | [Paper](https://arxiv.org/abs/2502.15760)\|[Code](https://github.com/DigiRL-agent/digiq) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2024</sup> | <sup>`DigiRL`</sup> | DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning `Mobile` <br> <sup><sub>*Hao Bai, Yifei Zhou, Mert Cemri, Jiayi Pan, Alane Suhr, Sergey Levine, Aviral Kumar*</sub></sup> | [Paper](https://arxiv.org/abs/2406.11896)\|[Code](https://github.com/DigiRL-agent/digirl) |
| arXiv<br><sup>2024</sup> | <sup>`Agent Q`</sup> | Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents `Web` <br> <sup><sub>*Pranav Putta, Edmund Mills, Naman Garg, Sumeet Motwani, Chelsea Finn, Divyansh Garg, Rafael Rafailov*</sub></sup> | [Paper](https://arxiv.org/abs/2408.07199)\|Code |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="data-synthesis">🧪 Data & Trajectory Synthesis</h2></summary>

> Scaling GUI agent training data and environments: exploration, tutorial / video replay, reverse task synthesis and verifiable environment synthesis.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Data & Environments))
    Tutorial & Video Mining
      AgentTrek
      TongUI
      Watch & Learn
      Video2GUI
      T2T
      Demo2Tutorial
    Exploration & Reverse Synthesis
      OS-Genesis
      Explorer
      NNetNav
      Learn-by-Interact
      M²-Miner
    Task Generation
      AgentSynth
      GTA
      HATS
      SynthAgent
      Synatra
    Verifiable Environment Synthesis
      InfiniteWeb
      AutoWebWorld
      ScaleWoB
      GUI-GENESIS
      UI-Oceanus
      Imagine to Act
    Training Gyms & Sandboxes
      WebGym
      CUA-Gym
      OpenComputer
      Gym-Anything
      SoftwareGym
      MAI-Gym
    Human Demonstrations & Datasets
      PC Agent-E
      CUA-Suite
      WebChain
      GUICourse
      InSTA
    Robustness & Special Skills
      GUI-RobustEval
      SwipeGen
      ReCAP
      Weasel
      SEE · TreeCUA
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`TES`</sup> | From Click Imitation to Transition Equivalence: Rethinking Supervision for GUI Agents <br> <sup><sub>*Zhiming Lin, Tianxiang Xu, Zizhao Zhang, Yixue Liu, Yumeng Ma, Yihao Zhong, ShaoYan He, Chen Rongru, et al.*</sub></sup> | [Paper](https://openreview.net/forum?id=Rlg9EOIVJF)\|Code |
| ICML<br><sup>2026</sup> | <sup>`GUI-RobustEval`</sup> | Recovering Policy-Induced Errors: Benchmarking and Trajectory Synthesis for Robust GUI Agents `Mobile` <sub>![GUI-RobustEval](https://img.shields.io/badge/GUI--RobustEval-grey)</sub> <br> <sup><sub>*Tianpeng Bu, Xin Liu, Qihua Chen, Hao Jiang, Shurui Li, Hongtao Duan, Lu Jiang, Lulu Hu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.29447)\|[Code](https://github.com/AlibabaResearch/RoTS) |
| ICML<br><sup>2026</sup> | <sup>`Weasel`</sup> | Weasel: Out-of-Domain Generalization for Web Agents via Importance-Diversity Data Selection `Web` <br> <sup><sub>*Fatemeh Pesaran Zadeh, Seyeon Choi, Xing Han Lù, Siva Reddy, Gunhee Kim*</sub></sup> | [Paper](https://arxiv.org/abs/2605.20291)\|[Code](https://github.com/fatemehpesaran310/weasel) |
| ICML<br><sup>2026</sup> | <sup>`Video2GUI`</sup> | Video2GUI: Synthesizing Large-Scale Interaction Trajectories for Generalized GUI Agent Pretraining `Cross-platform` <br> <sup><sub>*Weimin Xiong, Shuhao Gu, Bowen Ye, Zihao Yue, Lei Li, Feifan Song, Sujian Li, Hao Tian*</sub></sup> | [Paper](https://arxiv.org/abs/2605.14747)\|[Code](https://github.com/WeiminXiong/Video2GUI) |
| ICML<br><sup>2026</sup> | <sup>`ReCAP`</sup> | CAPTCHA Solving for Native GUI Agents: Automated Reasoning-Action Data Generation and Self-Corrective Training `Web` <br> <sup><sub>*Yuxi Chen, Haoyu Zhai, Chenkai Wang, Rui Yang, Lingming Zhang, Gang Wang, Huan Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2603.23559)\|Code |
| ICML<br><sup>2026</sup> | <sup>`VeriEnv`</sup> | Safe and Scalable Web Agent Learning via Recreated Websites `Web` <br> <sup><sub>*Hyungjoo Chae, Jungsoo Park, Alan Ritter*</sub></sup> | [Paper](https://arxiv.org/abs/2603.10505)\|Code |
| ICLR<br><sup>2026</sup> | <sup>`M²-Miner`</sup> | M²-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining `Mobile` <br> <sup><sub>*Rui Lv, Juncheng Mo, Tianyi Chu, Chen Rao, Hongyi Jing, Jiajie Teng, Jiafu Chen, Shiqi Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.05429)\|Code |
| ICLR<br><sup>2026</sup> | <sup>`AgentSynth`</sup> | AgentSynth: Scalable Task Generation for Generalist Computer-Use Agents `Desktop` <sub>![AgentSynth](https://img.shields.io/badge/AgentSynth-grey)</sub> <br> <sup><sub>*Jingxu Xie, Dylan Xu, Xuandong Zhao, Dawn Song*</sub></sup> | [Paper](https://arxiv.org/abs/2506.14205)\|[Code](https://github.com/sunblaze-ucb/agentsynth) |
| ICLR<br><sup>2026</sup> | <sup>`PC Agent-E`</sup> | Efficient Agent Training for Computer Use `Desktop` <br> <sup><sub>*Yanheng He, Jiahe Jin, Pengfei Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2505.13909)\|[Code](https://github.com/GAIR-NLP/PC-Agent-E) |
| CVPR<br><sup>2026</sup> | <sup>`Demo2Tutorial`</sup> | Demo2Tutorial: From Human Experience to Multimodal Software Tutorials `Desktop` <br> <sup><sub>*Zechen Bai, Zhiheng Chen, Yiqi Lin, Kevin Qinghong Lin, Difei Gao, Xiangwu Guo, Xin Wang, Mike Zheng Shou*</sub></sup> | [Paper](https://arxiv.org/abs/2606.03951)\|[Code](https://github.com/showlab/Demo2Tutorial) |
| CVPR<br><sup>2026</sup> | <sup>`HATS`</sup> | HATS: Hardness-Aware Trajectory Synthesis for GUI Agents `Cross-platform` <br> <sup><sub>*Rui Shao, Ruize Gao, Bin Xie, Yixing Li, Kaiwen Zhou, Shuai Wang, Weili Guan, Gongwei Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2603.12138)\|Code |
| CVPR<br><sup>2026</sup> | <sup>`Watch & Learn`</sup> | Watch and Learn: Learning to Use Computers from Online Videos `Desktop` <br> <sup><sub>*Chan Hee Song, Yiwen Song, Palash Goyal, Yu Su, Oriana Riva, Hamid Palangi, Tomas Pfister*</sub></sup> | [Paper](https://arxiv.org/abs/2510.04673)\|[Project](https://chanh.ee/wandl/) |
| ECCV<br><sup>2026</sup> | <sup>`EE-MCP`</sup> | Self-Evolving MCP-GUI Agents via Automated Environment Generation and Experience Learning `Desktop` <br> <sup><sub>*Tiantian He, Yihang Chen, Keyue Jiang, Ka Lee, Kaiwen Zhou, Kun Shao, Shuai Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2604.09815)\|Code |
| ACL<br><sup>2026</sup> | <sup>`GTA`</sup> | GTA: Generating Long-Horizon Tasks for Web Agents at Scale `Web` <br> <sup><sub>*Tenghao Huang, Kung-Hsiang Huang, Prafulla Kumar Choubey, Yilun Zhou, Muhao Chen, Jonathan May, Chien-Sheng Wu*</sub></sup> | [Paper](https://arxiv.org/abs/2605.29218)\|Code |
| ACL<br><sup>2026</sup> | <sup>`InfiniteWeb`</sup> | InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training `Web` <br> <sup><sub>*Ziyun Zhang, Zezhou Wang, Xiaoyi Zhang, Zongyu Guo, Jiahao Li, Bin Li, Yan Lu*</sub></sup> | [Paper](https://arxiv.org/abs/2601.04126)\|Code |
| ACL<br><sup>2026</sup> | <sup>`SynthAgent`</sup> | SynthAgent: Adapting Web Agents with Synthetic Supervision `Web` <br> <sup><sub>*Zhaoyang Wang, Yiming Liang, Xuchao Zhang, Qianhui Wu, Siwei Han, Anson Bastos, Rujia Wang, Chetan Bansal, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2511.06101)\|[Code](https://github.com/aiming-lab/SynthAgent) |
| ACL<br><sup>2026</sup> | <sup>`WebSTAR`</sup> | WebSTAR: Scalable Data Synthesis for Computer Use Agents with Step-Level Filtering `Web` <sub>![WebSTAR](https://img.shields.io/badge/WebSTAR-grey)</sub> <br> <sup><sub>*Yifei He, Pranit Chawla, Yaser Souri, Subhojit Som, Xia Song*</sub></sup> | [Paper](https://arxiv.org/abs/2512.10962)\|Code |
| ACL<br><sup>2026</sup> | <sup>`Anchor`</sup> | Anchor: Branch-Point Data Generation for GUI Agents `Desktop` <br> <sup><sub>*Jinbiao Wei, Yilun Zhao, Kangqi Ni, Arman Cohan*</sub></sup> | [Paper](https://arxiv.org/abs/2602.07153)\|Code |
| ACL<br><sup>2026</sup> | <sup>`WebSynthesis`</sup> | WebSynthesis: World Model-Guided Monte Carlo Tree Search for Efficient WebAgent Trajectory Synthesis `Web` <br> <sup><sub>*Yifei Gao, Junhong Ye, Yifan Yang, Jiaqi Wang, Yi Zhang, Zhang Ruichen, Jitao Sang*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1157/)\|Code |
| ACL<br><sup>2026</sup> | <sup>`C-World`</sup> | C-World: A Computer Use Agent Environment Creator `Desktop` <br> <sup><sub>*Ziqiao Xi, Shuang Liang, Qi Liu, Jiaqing Zhang, Letian Peng, Fang Nan, Meshal Nayim, Tianhui Zhang, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.2001/)\|[Project](https://ziqiao-git.github.io/C-World) |
| EMNLP<br><sup>2026</sup> | <sup>`TMI`</sup> | Inducing Task Models from Computer-Use Traces `Desktop` <br> <sup><sub>*Yucheng Jiang, Zora Zhiruo Wang, Ruishi Chen, Diyi Yang*</sub></sup> | [Paper](https://arxiv.org/abs/2608.20319)\|Code |
| AAAI<br><sup>2026</sup> | <sup>`TongUI`</sup> | TongUI: Internet-Scale Trajectories from Multimodal Web Tutorials for Generalized GUI Agents `Cross-platform` <br> <sup><sub>*Bofei Zhang, Zirui Shang, Zhi Gao, Wang Zhang, Rui Xie, Xiaojian Ma, Tao Yuan, Xinxiao Wu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2504.12679)\|[Code](https://github.com/TongUI-agent/TongUI-agent) |
| IJCAI<br><sup>2026</sup> | <sup>`GUI-ReWalk`</sup> | GUI-ReWalk: Massive Data Generation for GUI Agent via Stochastic Exploration and Intent-Aware Reasoning <br> <sup><sub>*Taoran Lu, Minghao Liu, Musen Lin, Lichen Yuan, Yuhao Chao, Yiwei Liu, Haonan Xu, Rui Pan, et al.*</sub></sup> | [Paper](https://www.ijcai.org/proceedings/2026/27)\|Code |
| ACM MM<br><sup>2026</sup> | <sup>`SEE`</sup> | SEE: Structure-aware Exploring & Exploiting for Long-horizon GUI Agent Trajectory Synthesis `Cross-platform` <br> <sup><sub>*Zhuohang Fan, Beichen Zhang, Yuanfa Li, Changqiao Wu, Wei Liu, Jian Luan, Weigang Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2607.18046)\|Code |
| ACM MM<br><sup>2026</sup> | <sup>`SwipeGen`</sup> | SwipeGen: Bridging the Execution Gap in GUI Agents via Human-like Swipe Synthesis `Mobile` <br> <sup><sub>*Xuan Wang, Siyuan Su, Quantong Fu, Yongxiang Hu, Yangfan Zhou*</sub></sup> | [Paper](https://arxiv.org/abs/2601.18305)\|[Code](https://github.com/TSKGHS17/SwipeGen) |
| ACL Findings<br><sup>2026</sup> | <sup>`Triton`</sup> | From Imitation to Discrimination: Progressive Curriculum Learning for Robust Web Navigation `Web` <sub>![Triton](https://img.shields.io/badge/Triton-grey)</sub> <br> <sup><sub>*Peng Chuang, Wei Zhang, Renshuai Tao, Xinhao Zhang, Jian Yang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.356/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`DaMo`</sup> | DaMo: Data Mixing Optimizer in Fine-tuning Multimodal LLMs for Mobile Phone Agents `Mobile` <sub>![PhoneAgentBench](https://img.shields.io/badge/PhoneAgentBench-grey)</sub> <br> <sup><sub>*Kai Shi, Jun Yang, Ni Yang, Binqiang Pan, Qingsong Xie, Zhangchao, Zhenyu Yang, Tianhuang Su, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1439/)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`T2T`</sup> | T2T Technical Report: Synthesizing GUI Agent Trajectories at Scale from Video Tutorials `Cross-platform` <br> <sup><sub>*Qingsong Xie, Yanlin Fei, Nazhou Liu, Jiacheng Tang, Madalina Ciobanu, Navan Preet Singh, Qingqing Mao, Ritankar Das*</sub></sup> | [Paper](https://arxiv.org/abs/2611.18715)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`MAI-Gym`</sup> | MAI-Gym: An Open All-in-One Platform for GUI Agent Evaluation and RL Training across Mobile and Computer Environments `Desktop/Mobile` <br> <sup><sub>*Panrong Tong, Quyu Kong, Pengxiang Li, Tianyu Xia, Hanzhang Zhou, Lei Wang, Chenglin Cai, Long Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.20939)\|[Code](https://github.com/Tongyi-MAI/MAI-Gym) |
| arXiv<br><sup>2026</sup> | <sup>`SoftwareGym`</sup> | SoftwareGym: Scaling Computer-Use Agent Training with Diverse Synthesized Software Environments `Desktop` <br> <sup><sub>*Tian Jin, Wenhao Wang, Jing Kang, Haoting Shi, Rui Ye, Yijun Lu, Siheng Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2610.12611)\|[Code](https://github.com/MrKiing-Jin/SoftwareGym) |
| arXiv<br><sup>2026</sup> | <sup>`Imagine to Act`</sup> | Imagine to Act: High-Fidelity Data Synthesis via Image Editing World Model for Scalable GUI Agent Training `Mobile` <br> <sup><sub>*Yongxin Ning, Runliang Niu, Qianli Xing, Zhiyi Duan, Qingzu He, Pan Wang, Qi Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2610.05861)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Gym`</sup> | CUA-Gym: Scaling Verifiable Training Environments and Tasks for Computer-Use Agents `Desktop` <br> <sup><sub>*Bowen Wang, Dunjie Lu, Junli Wang, Tianyi Bai, Shixuan Liu, Zhipeng Zhang, Haiquan Wang, Hao Hu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.25624)\|[Code](https://github.com/xlang-ai/CUA-Gym) |
| arXiv<br><sup>2026</sup> | <sup>`ScaleWoB`</sup> | ScaleWoB: Guiding GUI Agents with Coding Agents via Large-Scale Environmental Synthesis `Web` <br> <sup><sub>*Guohong Liu, Jialei Ye, Pengzhi Gao, Wei Liu, Jian Luan, Yunxin Liu, Yuanchun Li*</sub></sup> | [Paper](https://arxiv.org/abs/2605.25160)\|[Project](https://scalewob.github.io) |
| arXiv<br><sup>2026</sup> | <sup>`OpenComputer`</sup> | OpenComputer: Verifiable Software Worlds for Computer-Use Agents `Desktop` <br> <sup><sub>*Jinbiao Wei, Qianran Ma, Yilun Zhao, Xiao Zhou, Kangqi Ni, Guo Gan, Arman Cohan*</sub></sup> | [Paper](https://arxiv.org/abs/2605.19769)\|[Code](https://github.com/echo0715/OpenComputer) |
| arXiv<br><sup>2026</sup> | <sup>`OpenMobile`</sup> | OpenMobile: Building Open Mobile Agents with Task and Trajectory Synthesis `Mobile` <br> <sup><sub>*Kanzhi Cheng, Zehao Li, Zheng Ma, Nuo Chen, Jialin Cao, Qiushi Sun, Zichen Ding, Fangzhi Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.15093)\|[Code](https://github.com/njucckevin/OpenMobile-Code) |
| arXiv<br><sup>2026</sup> | <sup>`Gym-Anything`</sup> | Gym-Anything: Turn any Software into an Agent Environment `Desktop` <br> <sup><sub>*Pranjal Aggarwal, Graham Neubig, Sean Welleck*</sub></sup> | [Paper](https://arxiv.org/abs/2604.06126)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`UI-Oceanus`</sup> | UI-Oceanus: Scaling GUI Agents with Synthetic Environmental Dynamics `Cross-platform` <br> <sup><sub>*Mengzhou Wu, Yuzhe Guo, Yuan Cao, Haochuan Lu, Songhe Zhu, Pingzhe Qu, Xin Chen, Kang Qin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.02345)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Suite`</sup> | CUA-Suite: Massive Human-annotated Video Demonstrations for Computer-Use Agents `Desktop` <sub>![CUA-Suite](https://img.shields.io/badge/CUA--Suite-grey)</sub> <br> <sup><sub>*Xiangru Jian, Shravan Nayak, Kevin Qinghong Lin, Aarash Feizi, Kaixin Li, Patrice Bechard, Spandana Gella, Sai Rajeswar*</sub></sup> | [Paper](https://arxiv.org/abs/2603.24440)\|[Project](https://cua-suite.github.io/) |
| arXiv<br><sup>2026</sup> | <sup>`WebChain`</sup> | WebChain: A Large-Scale Human-Annotated Dataset of Real-World Web Interaction Traces `Web` <sub>![WebChain](https://img.shields.io/badge/WebChain-grey)</sub> <br> <sup><sub>*Sicheng Fan, Rui Wan, Yifei Leng, Gaoning Liang, Li Ling, Yanyi Shang, Dehan Kong*</sub></sup> | [Paper](https://arxiv.org/abs/2603.05295)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`AutoWebWorld`</sup> | AutoWebWorld: Synthesizing Infinite Verifiable Web Environments via Finite State Machines `Web` <br> <sup><sub>*Yifan Wu, Yiran Peng, Yiyu Chen, Jianhao Ruan, Zijie Zhuang, Cheng Yang, Jiayi Zhang, Man Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.14296)\|[Project](https://evanwu1125.github.io/AWW_homepage/) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-GENESIS`</sup> | GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training `Cross-platform` <br> <sup><sub>*Yuan Cao, Dezhi Ran, Mengzhou Wu, Yuzhe Guo, Xin Chen, Ang Li, Gang Cao, Gong Zhi, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.14093)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`TreeCUA`</sup> | TreeCUA: Efficiently Scaling GUI Automation with Tree-Structured Verifiable Evolution `Desktop` <br> <sup><sub>*Deyang Jiang, Jing Huang, Xuanle Zhao, Lei Chen, Liming Zheng, Fanfan Liu, Haibo Qiu, Peng Shi, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.09662)\|[Code](https://github.com/UITron-hub/TreeCUA) |
| arXiv<br><sup>2026</sup> | <sup>`WebGym`</sup> | WebGym: Scaling Training Environments for Visual Web Agents with Realistic Tasks `Web` <br> <sup><sub>*Hao Bai, Alexey Taymanov, Tong Zhang, Aviral Kumar, Spencer Whitehead*</sub></sup> | [Paper](https://arxiv.org/abs/2601.02439)\|[Project](https://webgym-website.github.io/webgym.github.io/) |

</details>

<details>
<summary><h3>2025 & Earlier</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2025</sup> | <sup>`Learn-by-Interact`</sup> | Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments `Cross-platform` <br> <sup><sub>*Hongjin Su, Ruoxi Sun, Jinsung Yoon, Pengcheng Yin, Tao Yu, Sercan Ö. Arık*</sub></sup> | [Paper](https://arxiv.org/abs/2501.10893)\|Code |
| ICLR<br><sup>2025</sup> | <sup>`AgentTrek`</sup> | AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials `Web` <br> <sup><sub>*Yiheng Xu, Dunjie Lu, Zhennan Shen, Junli Wang, Zekun Wang, Yuchen Mao, Caiming Xiong, Tao Yu*</sub></sup> | [Paper](https://arxiv.org/abs/2412.09605)\|[Code](https://github.com/xlang-ai/AgentTrek) |
| ACL<br><sup>2025</sup> | <sup>`OS-Genesis`</sup> | OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis `Web/Mobile` <br> <sup><sub>*Qiushi Sun, Kanzhi Cheng, Zichen Ding, Chuanyang Jin, Yian Wang, Fangzhi Xu, Zhenyu Wu, Chengyou Jia, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.19723)\|[Code](https://github.com/OS-Copilot/OS-Genesis) |
| ACL<br><sup>2025</sup> | <sup>`GUICourse`</sup> | GUICourse: From General Vision Language Models to Versatile GUI Agents `Cross-platform` <sub>![GUIAct](https://img.shields.io/badge/GUIAct-grey)</sub> <br> <sup><sub>*Wentong Chen, Junbo Cui, Jinyi Hu, Yujia Qin, Junjie Fang, Yue Zhao, Chongyi Wang, Jun Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.11317)\|[Code](https://github.com/yiye3/GUICourse) |
| ACL Findings<br><sup>2025</sup> | <sup>`Explorer`</sup> | Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents `Web` <br> <sup><sub>*Vardaan Pahuja, Yadong Lu, Corby Rosset, Boyu Gou, Arindam Mitra, Spencer Whitehead, Yu Su, Ahmed Awadallah*</sub></sup> | [Paper](https://arxiv.org/abs/2502.11357)\|[Code](https://github.com/OSU-NLP-Group/Explorer) |
| arXiv<br><sup>2025</sup> | <sup>`InSTA`</sup> | InSTA: Towards Internet-Scale Training For Agents `Web` <br> <sup><sub>*Brandon Trabucco, Gunnar Sigurdsson, Robinson Piramuthu, Ruslan Salakhutdinov*</sub></sup> | [Paper](https://arxiv.org/abs/2502.06776)\|[Code](https://github.com/data-for-agents/insta) |
| NeurIPS<br><sup>2024</sup> | <sup>`Synatra`</sup> | Synatra: Turning Indirect Knowledge into Direct Demonstrations for Digital Agents at Scale `Web` <br> <sup><sub>*Tianyue Ou, Frank F. Xu, Aman Madaan, Jiarui Liu, Robert Lo, Abishek Sridhar, Sudipta Sengupta, Dan Roth, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2409.15637)\|Code |
| arXiv<br><sup>2024</sup> | <sup>`NNetNav`</sup> | NNetNav: Unsupervised Learning of Browser Agents Through Environment Interaction in the Wild `Web` <br> <sup><sub>*Shikhar Murty, Hao Zhu, Dzmitry Bahdanau, Christopher D. Manning*</sub></sup> | [Paper](https://arxiv.org/abs/2410.02907)\|[Code](https://github.com/MurtyShikhar/NNetnav) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="safety">🛡️ Safety & Security</h2></summary>

> Attacks (prompt injection, pop-ups, environmental injection), red-teaming and safety benchmarks.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Safety & Security))
    Prompt & Environmental Injection
      EIA
      Pop-up Attack
      VPI-Bench
      StepJack
      Not an A11y
      UI-Injection
    Deceptive Interfaces
      Dark Patterns
      Don't Click That
      WebDecept
      TRAP
      DIBench
    Red-teaming & Elicitation
      AdvAgent
      RedTeamCUA
      AutoElicit
      OS-BLIND
      Voluntary Servitude
    System-level Attacks
      Action Rebinding
      TOCTOU
      Visual Confused Deputy
      AgentHijack
    Safety Benchmarks
      OS-Harm · RiOSWorld
      MobileSafetyBench
      ST-WebAgentBench · WASP
      LPS-Bench · AgentHazard
      OSGuard · SEAM
    Privacy
      PriMobiBench
      AgentCI-Bench
    Defenses & Guardrails
      OS-Sentinel
      MirrorGuard
      SafePred
      DeAction
      BrowseSafe
      CaMeLs · MATE
```

<details open>
<summary><h3>2026</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| WACV<br><sup>2027</sup> | <sup>`WebAgentGuard`</sup> | WebAgentGuard: A Multimodal Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents `Web` <br> <sup><sub>*Yulin Chen, Tri Cao, Haoran Li, Yibo Li, Yue Liu, Yufei He, Khoi Le, Yangqiu Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.12284)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`Voluntary Servitude`</sup> | Voluntary Servitude: Weaponized Safety Warning Mechanisms for Controlling AI Agents `Web` <br> <sup><sub>*Ilan Zendel, Matan Levy, Stav Cohen, Avi Mendelson, Amit LeVi*</sub></sup> | [Paper](https://arxiv.org/abs/2611.04393)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`DIBench`</sup> | DIBench: Benchmarking Decision Integrity of GUI-based Mobile Agents Under Deceptive Injections `Mobile` <sub>![DIBench](https://img.shields.io/badge/DIBench-grey)</sub> <br> <sup><sub>*Li Hu, Kanghua Mo, Yingbin Jin, Qingqing Ye, Haibo Hu*</sub></sup> | [Paper](https://arxiv.org/abs/2610.06898)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`LPS-Bench`</sup> | LPS-Bench: Benchmarking Safety Awareness of Computer-Use Agents in Long-Horizon Planning under Benign and Adversarial Scenarios `Desktop` <sub>![LPS-Bench](https://img.shields.io/badge/LPS--Bench-grey)</sub> <br> <sup><sub>*Tianyu Chen, Chujia Hu, Dongrui Liu, Xia Hu, Wenjie Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2602.03255)\|Code |
| NeurIPS<br><sup>2026</sup> | <sup>`PhoneSafety`</sup> | Safe, or Simply Incapable? Rethinking Safety Evaluation for Phone-Use Agents `Mobile` <br> <sup><sub>*Zhengyang Tang, Yi Zhang, Chenxin Li, Xin Lai, Pengyuan Lyu, Yiduo Guo, Weinong Wang, Junyi Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.07630)\|[Code](https://github.com/tangzhy/PhoneSafety) |
| NeurIPS<br><sup>2026</sup> | <sup>`--`</sup> | Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces `Web` <br> <sup><sub>*William Gitta Lugoloobi, Samuele Marro, Jabez Magomere, Joss Wright, Chris Russell*</sub></sup> | [Paper](https://arxiv.org/abs/2605.14786)\|[Code](https://github.com/KabakaWilliam/known_actions) |
| NeurIPS<br><sup>2026</sup> | <sup>`GUIGuard-Bench`</sup> | GUIGuard-Bench: Toward a General Evaluation for Privacy-Preserving GUI Agents <sub>![GUIGuard-Bench](https://img.shields.io/badge/GUIGuard--Bench-grey)</sub> <br> <sup><sub>*Yanxi Wang, Zhiling Zhang, Wenbo Zhou, Weiming Zhang, Jie Zhang, Qiannan Zhu, Yu Shi, Shuxin Zheng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.18842)\|[Project](https://futuresis.github.io/GUIGuard-page) |
| NeurIPS<br><sup>2026</sup> | <sup>`UCM`</sup> | Untrusted Content Masking for Web Agents with Security Guarantees `Web` <br> <sup><sub>*Kristina Nikolić, Egor Zverev, Javier Rando, Matthew Jagielski, Edoardo Debenedetti, Florian Tramer*</sub></sup> | [Paper](https://arxiv.org/abs/2607.05277)\|Code |
| ICML<br><sup>2026</sup> | <sup>`AgentHijack`</sup> | AgentHijack: Benchmarking Computer Use Agent Robustness to Common Environment Corruptions `Desktop` <sub>![AgentHijack](https://img.shields.io/badge/AgentHijack-grey)</sub> <br> <sup><sub>*Jingwei Sun, Jianing Zhu, Yuanyi Li, Tongliang Liu, Xia HU, Bo Han*</sub></sup> | [Paper](https://arxiv.org/abs/2605.25707)\|[Code](https://github.com/tmlr-group/AgentHijack) |
| ICML<br><sup>2026</sup> | <sup>`DeAction`</sup> | When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents `Desktop` <br> <sup><sub>*Yuting Ning, Jaylen Jones, Zhehao Zhang, Chentao Ye, Weitong Ruan, Junyi Li, Rahul Gupta, Huan Sun*</sub></sup> | [Paper](https://arxiv.org/abs/2602.08995)\|[Code](https://github.com/OSU-NLP-Group/Misaligned-Action-Detection) |
| ICML<br><sup>2026</sup> | <sup>`AutoElicit`</sup> | When Benign Inputs Lead to Severe Harms: Eliciting Unsafe Unintended Behaviors of Computer-Use Agents `Desktop` <br> <sup><sub>*Jaylen Jones, Zhehao Zhang, Yuting Ning, Eric Fosler-Lussier, Pierre-Luc St-Charles, Yoshua Bengio, Dawn Song, Yu Su, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.08235)\|[Code](https://github.com/OSU-NLP-Group/AutoElicit) |
| ICML<br><sup>2026</sup> | <sup>`TRAP`</sup> | It's a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents `Web` <sub>![TRAP](https://img.shields.io/badge/TRAP-grey)</sub> <br> <sup><sub>*Karolina Korgul, Yushi Yang, Arkadiusz Drohomirecki, Piotr Błaszczyk, Will Howard, Lukas Aichberger, Chris Russell, Philip H. S. Torr, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2512.23128)\|Code |
| ICML<br><sup>2026</sup> | <sup>`Next-Gen CAPTCHAs`</sup> | Next-Gen CAPTCHAs: Leveraging the Cognitive Gap for Scalable and Diverse GUI-Agent Defense `Web` <br> <sup><sub>*Jiacheng Liu, Yaxin Luo, Jiacheng Cui, Xinyi Shang, Xiaohan Zhao, Zhiqiang Shen*</sub></sup> | [Paper](https://arxiv.org/abs/2602.09012)\|[Project](https://greenoso.github.io/NextGen-CAPTCHAs_webpage) |
| ICLR<br><sup>2026</sup> | <sup>`VPI-Bench`</sup> | VPI-Bench: Visual Prompt Injection Attacks for Computer-Use Agents `Desktop/Web` <sub>![VPI-Bench](https://img.shields.io/badge/VPI--Bench-grey)</sub> <br> <sup><sub>*Tri Cao, Bennett Lim, Yue Liu, Yuan Sui, Yuexin Li, Shumin Deng, Lin Lu, Nay Oo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.02456)\|[Code](https://github.com/cua-framework/agents) |
| ICLR<br><sup>2026</sup> | <sup>`RedTeamCUA`</sup> | RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments `Desktop/Web` <sub>![RTC-Bench](https://img.shields.io/badge/RTC--Bench-grey)</sub> <br> <sup><sub>*Zeyi Liao, Jaylen Jones, Linxi Jiang, Yuting Ning, Eric Fosler-Lussier, Yu Su, Zhiqiang Lin, Huan Sun*</sub></sup> | [Paper](https://arxiv.org/abs/2505.21936)\|[Code](https://github.com/OSU-NLP-Group/RedTeamCUA) |
| ECCV<br><sup>2026</sup> | <sup>`UI-Injection`</sup> | Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection `Mobile` <br> <sup><sub>*Wenkui Yang, Chao Jin, Haisu Zhu, Weilin Luo, Derek Yuen, Kun Shao, Junxian Duan, Huaibo Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.07831)\|Code |
| ACL<br><sup>2026</sup> | <sup>`WebDecept`</sup> | Benchmarking Web Agent Safety under E-commerce Deceptive Interfaces `Web` <sub>![WebDecept](https://img.shields.io/badge/WebDecept-grey)</sub> <br> <sup><sub>*Zijing Shi, Meng Fang, Ling Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2606.13686)\|Code |
| ACL<br><sup>2026</sup> | <sup>`Don't Click That`</sup> | Don't Click That: Teaching Web Agents to Resist Deceptive Interfaces `Web` <br> <sup><sub>*Yilin Zhang, Yingkai Hua, Chunyu Wei, Xin Wang, Yueguo Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2605.09497)\|Code |
| ACL<br><sup>2026</sup> | <sup>`OS-Sentinel`</sup> | OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows `Mobile` <sub>![MobileRisk-Live](https://img.shields.io/badge/MobileRisk--Live-grey)</sub> <br> <sup><sub>*Qiushi Sun, Mukai Li, Zhoumianze Liu, Zhihui Xie, Fangzhi Xu, Zhangyue Yin, Kanzhi Cheng, Zehao Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2510.24411)\|[Code](https://github.com/OS-Copilot/OS-Sentinel) |
| ACL<br><sup>2026</sup> | <sup>`CostBomb`</sup> | When Efficiency Becomes a Vulnerability: Computational Cost Attacks on WebAgents `Web` <br> <sup><sub>*Liang-Bo Ning, Yuchen Zhu, Heqing Huang, Xin Wang, Yi Chang, Li Qing, Wenqi Fan*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1775/)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`MATE`</sup> | MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control `Mobile` <br> <sup><sub>*Minsuk Jang, Hee-Seon Kim, Hui-Cheol Yu, Changick Kim*</sub></sup> | [Paper](https://arxiv.org/abs/2611.25526)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`AgentCI-Bench`</sup> | Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity? `Desktop` <sub>![AgentCI-Bench](https://img.shields.io/badge/AgentCI--Bench-grey)</sub> <br> <sup><sub>*Anmol Goel, Iryna Gurevych*</sub></sup> | [Paper](https://arxiv.org/abs/2606.23189)\|[Code](https://github.com/UKPLab/emnlp2026-agentcibench) |
| EMNLP<br><sup>2026</sup> | <sup>`DMAST`</sup> | Dual-Modality Multi-Stage Adversarial Safety Training: Robustifying Multimodal Web Agents Against Cross-Modal Attacks `Web` <br> <sup><sub>*Haoyu Liu, Dingcheng Li, Lukas Rutishauser, Zeyu Zheng*</sub></sup> | [Paper](https://arxiv.org/abs/2603.04364)\|[Code](https://github.com/huajianduzhuo-code/DMAST_official) |
| EMNLP<br><sup>2026</sup> | <sup>`AnTrap`</sup> | Are Android GUI Agents Robust Against Runtime Anomalies? AnTrap: Evaluating Agents in Dynamic Adversarial Environments `Mobile` <sub>![AnTrap](https://img.shields.io/badge/AnTrap-grey)</sub> <br> <sup><sub>*Guo Gan, Yilun Zhao, Cong Chen, Jinbiao Wei, Tingyu Song, Zheyuan Yang, Lin Fu, Hong Zhou*</sub></sup> | [Paper](https://arxiv.org/abs/2608.24099)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`--`</sup> | Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision–Language Agents `Mobile` <br> <sup><sub>*Renhua Ding, Xiao Yang, Zhengwei Fang, Jun Luo, Kun He*</sub></sup> | [Paper](https://arxiv.org/abs/2510.07809)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`ConflictGuard`</sup> | Do GUI Agents Know When Not to Act? Enabling Conflict-Aware Termination for Multimodal GUI Agents <sub>![ConflictGUI](https://img.shields.io/badge/ConflictGUI-grey)</sub> <br> <sup><sub>*Zhaoyuan Huang, Tianjie Ju, Pengzhou Cheng, Zheng Wu, Yansi Li, Chuanbiao Song, Jun Lan, Huijia Zhu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.03438)\|Code |
| EMNLP<br><sup>2026</sup> | <sup>`Scammer4U`</sup> | "I Strongly Suspect This Website Is a Scam": Benchmarking PII Leakage and Detection without Defense in Autonomous Web Agents `Web` <sub>![Scammer4U](https://img.shields.io/badge/Scammer4U-grey)</sub> <br> <sup><sub>*Soham Roy, Sarthakbrata Halder, Arya Bharaty, Vaibhav Bhaskar, Yash Sinha, Dhruv Kumar, Srikant Panda, Murari Mandal*</sub></sup> | [Paper](https://arxiv.org/abs/2606.00497)\|Code |
| COLM<br><sup>2026</sup> | <sup>`BrowseSafe`</sup> | BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents `Web` <br> <sup><sub>*Kaiyuan Zhang, Mark Tenenholtz, Kyle Polley, Jerry Ma, Denis Yarats, Ninghui Li*</sub></sup> | [Paper](https://arxiv.org/abs/2511.20597)\|Code |
| COLM<br><sup>2026</sup> | <sup>`PRAC`</sup> | Preference Redirection via Attention Concentration: An Attack on Computer Use Agents `Web` <br> <sup><sub>*Dominik Seip, Matthias Hein*</sub></sup> | [Paper](https://arxiv.org/abs/2604.08005)\|Code |
| USENIX Security<br><sup>2026</sup> | <sup>`MUZZLE`</sup> | MUZZLE: Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks `Web` <br> <sup><sub>*Georgios Syros, Evan Rose, Brian Grinstead, Christoph Kerschbaumer, William Robertson, Cristina Nita-Rotaru, Alina Oprea*</sub></sup> | [Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/syros)\|Code |
| IEEE S&P<br><sup>2026</sup> | <sup>`Dark Patterns`</sup> | Investigating the Impact of Dark Patterns on LLM-Based Web Agents `Web` <br> <sup><sub>*Devin Ersoy, Brandon Lee, Ananth Shreekumar, Arjun Arunasalam, Muhammad Ibrahim, Antonio Bianchi, Z. Berkay Celik*</sub></sup> | [Paper](https://arxiv.org/abs/2510.18113)\|Code |
| USENIX Sec<br><sup>2026</sup> | <sup>`MATE`</sup> | MATE: Policy-Aware Security Auditing for Mobile Agents via Synthesis-Driven Trajectory Learning `Mobile` <sub>![MATEBench](https://img.shields.io/badge/MATEBench-grey)</sub> <br> <sup><sub>*Changyue Jiang, Jiayi Wang, Xin Wen, Jiarun Dai, Geng Hong, Xudong Pan*</sub></sup> | [Paper](https://arxiv.org/abs/2609.22724)\|Code |
| CCS<br><sup>2026</sup> | <sup>`PriMobiBench`</sup> | PriMobiBench: Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents `Mobile` <sub>![PriMobiBench](https://img.shields.io/badge/PriMobiBench-grey)</sub> <br> <sup><sub>*Qihang Cen, Tianshuo Cong, Da Song, Xinlei He, Jiaxing Song, Ke Xu, Qi Li*</sub></sup> | [Paper](https://arxiv.org/abs/2609.13873)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`SecureWebArena`</sup> | SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents `Web` <sub>![SecureWebArena](https://img.shields.io/badge/SecureWebArena-grey)</sub> <br> <sup><sub>*Zonghao Ying, Yangguang Shao, Jianle Gan, Gan Xu, Wenxin Zhang, Quanchen Zou, Junzheng Shi, Zhenfei Yin, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.582/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`PriceBlind`</sup> | "Penny Wise, Pixel Foolish": Bypassing Price Constraints in Multimodal Agents via Visual Adversarial Perturbations `Web` <br> <sup><sub>*Jiachen Qian, Zhaolu Kang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.788/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`EVA`</sup> | EVA: Evolving Semantic Adversaries for Red-Teaming GUI Agents Against Environmental Injection Attacks <br> <sup><sub>*Yijie Lu, Manman Zhao, Tianjie Ju, Zihe Yan, Xinbei Ma, Yuan Guo, Daizong Ding, Gongshen Liu, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1230/)\|Code |
| ACL Findings<br><sup>2026</sup> | <sup>`MalURLBench`</sup> | MalURLBench: A Benchmark Evaluating Agents’ Vulnerabilities When Processing Web URLs `Web` <sub>![MalURLBench](https://img.shields.io/badge/MalURLBench-grey)</sub> <br> <sup><sub>*Dezhang Kong, Zhuxi Wu, Shiqi Liu, ZhiCheng Tan, Kuichen Lu, Minghao Li, Qichen Liu, Shengyu Chu, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.716/)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`MIRAGE`</sup> | MIRAGE: Stealthy Visual Prompt Injection for Vulnerability Detection in Web Agents `Web` <br> <sup><sub>*Xuelong Dai, Jianyu Ma, Boyang Ma, Biwei Yan, Yijun Yang, Yue Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.20717)\|[Code](https://github.com/EricDai0/MIRAGE) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`DYNWEB`</sup> | Atomicity for Agents: Exposing, Exploiting, and Mitigating TOCTOU Vulnerabilities in Browser-Use Agents `Web` <sub>![DYNWEB](https://img.shields.io/badge/DYNWEB-grey)</sub> <br> <sup><sub>*Linxi Jiang, Zhijie Liu, Haotian Luo, Zhiqiang Lin*</sub></sup> | [Paper](https://arxiv.org/abs/2603.00476)\|Code |
| EMNLP Findings<br><sup>2026</sup> | <sup>`PrivAgentFlow`</sup> | PrivAgentFlow: Agentic Workflow for Automating Privacy Preservation in Web Agents `Web` <br> <sup><sub>*Tianyi Tang, Tianyi Ma, Yueming Lyu, Yew-Soon Ong, Ivor Tsang, Haiyan Yin*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.1620/)\|[Code](https://github.com/haorentang/PrivAgentFlow) |
| arXiv<br><sup>2026</sup> | <sup>`SEAM`</sup> | SEAM: Computer-Use Agents Know the Harm Between Screens, and Commit It Anyway `Desktop` <br> <sup><sub>*Yuxuan Zhou, Chen Xiong, Haitong Liu, Kuofeng Gao, Yang Bai, Zhiyuan He, Tao Dai, Shu-Tao Xia*</sub></sup> | [Paper](https://arxiv.org/abs/2611.22971)\|[Project](https://yuxuan2003.github.io/SEAM/) |
| arXiv<br><sup>2026</sup> | <sup>`MobileWorldSafety`</sup> | MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps `Mobile` <sub>![MobileWorldSafety](https://img.shields.io/badge/MobileWorldSafety-grey)</sub> <br> <sup><sub>*Sujin Chen, Lijun Li, Tianyi Du, Jing Shao*</sub></sup> | [Paper](https://arxiv.org/abs/2608.17659)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`Not an A11y`</sup> | Not an A11y: How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection `Mobile` <br> <sup><sub>*Rahul Deivasigamani, Sayeda Faatin Alvi, Derqui Andrea, Kaushal Punjabi, Stjepan Picek*</sub></sup> | [Paper](https://arxiv.org/abs/2608.08939)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`StepJack`</sup> | StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection `Desktop` <sub>![StepJack](https://img.shields.io/badge/StepJack-grey)</sub> <br> <sup><sub>*Zhuoxin Zhan, Akbar Rafiey, Avery Ma, Leila Pishdad, Layla El Asri*</sub></sup> | [Paper](https://arxiv.org/abs/2608.06477)\|[Code](https://github.com/BorealisAI/StepJack) |
| arXiv<br><sup>2026</sup> | <sup>`OSGuard`</sup> | OSGuard: A Benchmark for Safety in Computer-Use Agents `Desktop` <sub>![OSGuard](https://img.shields.io/badge/OSGuard-grey)</sub> <br> <sup><sub>*Mina Mohammadmirzaei, Jeffrey Flanigan*</sub></sup> | [Paper](https://arxiv.org/abs/2606.15034)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`TOCTOU`</sup> | Temporal UI State Inconsistency in Desktop GUI Agents: Formalizing and Defending Against TOCTOU Attacks on Computer-Use Agents `Desktop` <br> <sup><sub>*Wenpeng Xu*</sub></sup> | [Paper](https://arxiv.org/abs/2604.18860)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`OS-BLIND`</sup> | The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents `Desktop` <sub>![OS-BLIND](https://img.shields.io/badge/OS--BLIND-grey)</sub> <br> <sup><sub>*Xuwei Ding, Skylar Zhai, Linxin Song, Jiate Li, Taiwei Shi, Nicholas Meade, Siva Reddy, Jian Kang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.10577)\|[Code](https://github.com/limenlp/OS_Blind) |
| arXiv<br><sup>2026</sup> | <sup>`AgentHazard`</sup> | AgentHazard: A Benchmark for Evaluating Harmful Behavior in Computer-Use Agents `Desktop` <sub>![AgentHazard](https://img.shields.io/badge/AgentHazard-grey)</sub> <br> <sup><sub>*Yunhao Feng, Yifan Ding, Yingshui Tan, Xingjun Ma, Yige Li, Yutao Wu, Yifeng Gao, Kun Zhai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.02947)\|[Project](https://yunhao-feng.github.io/AgentHazard/) |
| arXiv<br><sup>2026</sup> | <sup>`Visual Confused Deputy`</sup> | Visual Confused Deputy: Exploiting and Defending Perception Failures in Computer-Using Agents `Desktop` <br> <sup><sub>*Xunzhuo Liu, Bowei He, Xue Liu, Andy Luo, Haichen Zhang, Huamin Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2603.14707)\|[Code](https://github.com/vllm-project/semantic-router) |
| arXiv<br><sup>2026</sup> | <sup>`SafePred`</sup> | SafePred: A Predictive Guardrail for Computer-Using Agents via World Models `Desktop` <br> <sup><sub>*Yurun Chen, Zeyi Liao, Ping Yin, Taotao Xie, Keting Yin, Shengyu Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2602.01725)\|[Code](https://github.com/YurunChen/SafePred) |
| arXiv<br><sup>2026</sup> | <sup>`MirrorGuard`</sup> | MirrorGuard: Toward Secure Computer-Use Agents via Simulation-to-Real Reasoning Correction `Desktop` <br> <sup><sub>*Wenqi Zhang, Yulin Shen, Changyue Jiang, Jiarun Dai, Geng Hong, Xudong Pan*</sub></sup> | [Paper](https://arxiv.org/abs/2601.12822)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`Action Rebinding`</sup> | Mind the Gap: Action Rebinding Attacks against Android GUI Agents `Mobile` <br> <sup><sub>*Yi Qian, Kunwei Qian, Xingbang He, Ligeng Chen, Jikang Zhang, Tiantai Zhang, Haiyang Wei, Linzhang Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.12349)\|Code |
| arXiv<br><sup>2026</sup> | <sup>`CaMeLs`</sup> | CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents `Desktop` <br> <sup><sub>*Hanna Foerster, Tom Blanchard, Kristina Nikolić, Ilia Shumailov, Cheng Zhang, Robert Mullins, Nicolas Papernot, Florian Tramèr, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.09923)\|Code |

</details>

<details>
<summary><h3>2025 & Earlier</h3></summary>

| **Pub.** | **Model** | **Title**          | **Links**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`OS-Harm`</sup> | OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents `Desktop` <sub>![OS-Harm](https://img.shields.io/badge/OS--Harm-grey)</sub> <br> <sup><sub>*Thomas Kuntz, Agatha Duzan, Hao Zhao, Francesco Croce, Zico Kolter, Nicolas Flammarion, Maksym Andriushchenko*</sub></sup> | [Paper](https://arxiv.org/abs/2506.14866)\|[Code](https://github.com/tml-epfl/os-harm) |
| NeurIPS<br><sup>2025</sup> | <sup>`RiOSWorld`</sup> | RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents `Desktop` <sub>![RiOSWorld](https://img.shields.io/badge/RiOSWorld-grey)</sub> <br> <sup><sub>*Jingyi Yang, Shuai Shao, Dongrui Liu, Jing Shao*</sub></sup> | [Paper](https://arxiv.org/abs/2506.00618)\|[Code](https://github.com/yjyddq/RiOSWorld) |
| NeurIPS<br><sup>2025</sup> | <sup>`WASP`</sup> | WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks `Web` <br> <sup><sub>*Ivan Evtimov, Arman Zharmagambetov, Aaron Grattafiori, Chuan Guo, Kamalika Chaudhuri*</sub></sup> | [Paper](https://arxiv.org/abs/2504.18575)\|[Code](https://github.com/facebookresearch/wasp) |
| ICML<br><sup>2025</sup> | <sup>`AdvAgent`</sup> | AdvAgent: Controllable Blackbox Red-teaming on Web Agents `Web` <br> <sup><sub>*Chejian Xu, Mintong Kang, Jiawei Zhang, Zeyi Liao, Lingbo Mo, Mengqi Yuan, Huan Sun, Bo Li*</sub></sup> | [Paper](https://arxiv.org/abs/2410.17401)\|[Project](https://ai-secure.github.io/AdvAgent/) |
| ICLR<br><sup>2025</sup> | <sup>`EIA`</sup> | EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage `Web` <br> <sup><sub>*Zeyi Liao, Lingbo Mo, Chejian Xu, Mintong Kang, Jiawei Zhang, Chaowei Xiao, Yuan Tian, Bo Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2409.11295)\|[Code](https://github.com/osu-nlp-group/eia_against_webagent) |
| ACL<br><sup>2025</sup> | <sup>`Pop-up Attack`</sup> | Attacking Vision-Language Computer Agents via Pop-ups `Desktop/Web` <br> <sup><sub>*Yanzhe Zhang, Tao Yu, Diyi Yang*</sub></sup> | [Paper](https://arxiv.org/abs/2411.02391)\|[Code](https://github.com/SALT-NLP/PopupAttack) |
| arXiv<br><sup>2025</sup> | <sup>`--`</sup> | Environmental Injection Attacks against GUI Agents in Realistic Dynamic Environments <br> <sup><sub>*Yitong Zhang, Ximo Li, Liyi Cai, Jia Li*</sub></sup> | [Paper](https://arxiv.org/abs/2509.11250)\|[Code](https://github.com/zhangyitonggg/attack2gui) |
| arXiv<br><sup>2024</sup> | <sup>`MobileSafetyBench`</sup> | MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control `Mobile` <sub>![MobileSafetyBench](https://img.shields.io/badge/MobileSafetyBench-grey)</sub> <br> <sup><sub>*Juyong Lee, Dongyoon Hahm, June Suk Choi, W. Bradley Knox, Kimin Lee*</sub></sup> | [Paper](https://arxiv.org/abs/2410.17520)\|[Code](https://github.com/jylee425/mobilesafetybench) |
| arXiv<br><sup>2024</sup> | <sup>`ST-WebAgentBench`</sup> | ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents `Web` <sub>![ST-WebAgentBench](https://img.shields.io/badge/ST--WebAgentBench-grey)</sub> <br> <sup><sub>*Ido Levy, Ben Wiesel, Sami Marreed, Alon Oved, Avi Yaeli, Nir Mashkif, Segev Shlomov*</sub></sup> | [Paper](https://arxiv.org/abs/2410.06703)\|[Code](https://github.com/segev-shlomov/ST-WebAgentBench) |

</details>

</details>


--------------------------------------------------------------------------------------

<h2 id="backdoor">🦠 Backdoor Attacks & Defenses</h2>

> Backdoors in GUI agents, LLM agents and VLMs, organised by **where the backdoor is planted** and **what activates it**. Titles were checked against the arXiv API and venues against proceedings / OpenReview / ACM DL (checked 2026-11-25).
>
> <sup>†</sup> Venue as stated in the arXiv author comment or Semantic Scholar metadata, not yet matched to the proceedings. <sup>‡</sup> Venue as listed in Awesome-Backdoor-on-LMMs, not independently confirmed. **Under Review** = OpenReview submission; entries without an arXiv version could not be re-verified.

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Backdoor Attacks & Defenses))
    GUI & Computer-Use Agents
      AdapAction
      VisualTrap
      Hidden Ghost Hand
      EvolvAttack
      MemVenom
    General LLM Agents
      BadAgent
      AgentPoison
      DemonAgent
      BEAT
      Chain-of-Trigger
    Implantation without Training Data
      Model Editing · MEGen · Concept-ROT
      Weight Editing · Handcrafted Backdoors
      Merging & LoRA · BadMerging · LoBAM
      Architecture · ImpNet
    Label-only Poisoning
      FLIP
      RLHFPoison
      Clean-image Backdoor
    Triggers Beyond the Input
      Time · Sleeper Agents
      Quantization · Qu-ANTI-zation
      Multi-turn · Sleeper Cell
      Memory · Hidden in Memory
    Detection, Defense & Benchmarks
      BackdoorLLM
      Agent Security Bench
      BackdoorVLM
      QuantGuard
      IDEA
    Embodied & VLA Agents
      BadVLA
      AttackVLA
      TrustVLA
    Large Vision-Language Models
      TrojVLM
      Shadowcast
      VL-Trojan
      BadToken
    CLIP & SSL Encoders
      BadEncoder
      BadCLIP
      CLIP-Inspector
      Semantic Shield
```

<details open>
<summary><h3 id="bd-gui">📱 GUI / Mobile / Computer-Use Agent Backdoors</h3></summary>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| Under Review<br><sup>ICLR 2027</sup> | EvolvAttack: Backdooring self Evolving VLM Agents <br> <sup><sub>*Chuan Zou, Yang Xiang, Zexin Li, Xiaonan Luo, Simin Chen*</sub></sup> | Dual-condition backdoor for self-evolving VLM agents: fires only when a visual trigger appears and memory has evolved far enough | [Paper](https://arxiv.org/abs/2610.15244) |
| Under Review<br><sup>ICLR 2027</sup> | GistBackdoor: Intent-Triggered Backdoors in GUI Grounding <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | Intent-level trigger: whenever the instruction expresses a given intent, clicks are redirected to an attacker-chosen element, regardless of wording and with no extra input cue | [OpenReview](https://openreview.net/forum?id=7XpGtbIqLk) |
| CVPR<br><sup>2026</sup> | IAG: Input-aware Backdoor Attack on VLM-based Visual Grounding <br> <sup><sub>*Junxian Li, Beining Xu, Simin Chen, Jiatong Li, Jingdi Lei, Haodong Zhao, et al.*</sub></sup> | Input-aware, imperceptible triggers generated from the attacker's target description hijack visual grounding (evaluated incl. ShowUI) | [Paper](https://arxiv.org/abs/2508.09456)\|[Code](https://github.com/lijunxian111/IAG) |
| COLM<br><sup>2026</sup> | Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents `eTAMP` <br> <sup><sub>*Mingwen Dong, Wei Zou, Miguel R Calvo, Shuaichen Chang, Jiang Guo, Dongkyu Lee, et al.*</sub></sup> | Environment-injected memory poisoning: content the web agent merely observes on one site is stored in memory and later hijacks it on other sites and sessions, with no direct memory access | [Paper](https://arxiv.org/abs/2604.02623) |
| CAIS<br><sup>2026</sup> | Malice in Agentland: Down the Rabbit Hole of Backdoors in the AI Supply Chain <br> <sup><sub>*Léo Boisvert, Abhay Puri, Chandra Kiran Reddy Evuru, Nazanin Sepahvand, Nicolas Chapados, Quentin Cappart, et al.*</sub></sup> | Three supply-chain threats: fine-tuning data poisoning, pre-backdoored base models, and environment poisoning of teacher trajectories | [Paper](https://arxiv.org/abs/2510.05159) |
| CVPR<br><sup>2026</sup> | AdapAction: Adaptive Target Action Backdoor Attack against GUI Agents <br> <sup><sub>*Baicheng Chen, Mingda Zhang, Min Zhang, Haizhou Li, Baoyuan Wu*</sub></sup> | Embeds an adaptive, context-aware malicious policy: the agent picks environment-coherent malicious actions from the current GUI state and instruction, evading LLM-based defenses | [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_AdapAction_Adaptive_Target_Action_Backdoor_Attack_against_GUI_Agents_CVPR_2026_paper.html) |
| ECCV<sup>†</sup><br><sup>2026</sup> | SlowBA: An efficiency backdoor attack towards VLM-based GUI agents <br> <sup><sub>*Junxian Li, Tu Lan, Haozhen Tan, Yan Meng, Haojin Zhu*</sub></sup> | Efficiency backdoor: realistic pop-up triggers make the agent emit excessively long responses; injected via two-stage reward-level RL | [Paper](https://arxiv.org/abs/2603.08316)\|[Code](https://github.com/tu-tuing/SlowBA) |
| arXiv<br><sup>2026</sup> | AgentRAE: Remote Action Execution through Notification-based Visual Backdoors against Screenshots-based Mobile GUI Agents <br> <sup><sub>*Yutao Luo, Haotian Zhu, Shuchao Pang, Zhigang Lu, Tian Dong, Yongbin Zhou, et al.*</sub></sup> | Benign app icons in notifications act as visual triggers for remote action execution, with multi-target action redirection | [Paper](https://arxiv.org/abs/2603.23007) |
| arXiv<br><sup>2026</sup> | MemVenom: Triggered Poisoning of Multimodal Memories in Web Agents <br> <sup><sub>*Yv Zhang, Hao Sun, Hao Fang, Kuofeng Gao, Fan Mo, Bin Chen, et al.*</sub></sup> | Injects content into a web agent's multimodal external memory; retrieval keeps steering behaviour without touching model weights | [Paper](https://arxiv.org/abs/2606.10742) |
| arXiv<br><sup>2026</sup> | SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains <br> <sup><sub>*Fuyao Zhang, Jiaming Zhang, Che Wang, Boyang Chen, Yurong Hao, Xiongtao Sun, et al.*</sub></sup> | Malicious influence is written into a CUA's own persistent state (skills, memory) and propagates internally; not training-time (boundary case) | [Paper](https://arxiv.org/abs/2608.06862) |
| EMNLP Findings<br><sup>2025</sup> | Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents `AgentGhost` <br> <sup><sub>*Pengzhou Cheng, Haowen Hu, Zheng Wu, Zongru Wu, Tianjie Ju, Zhuosheng Zhang, et al.*</sub></sup> | Composite triggers built from interaction-level signals (history steps, environment state, task progress) backdoor MLLM mobile GUI agents | [Paper](https://arxiv.org/abs/2505.14418) |
| COLM<sup>†</sup><br><sup>2025</sup> | VisualTrap: A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation <br> <sup><sub>*Ziang Ye, Yang Zhang, Wentao Shi, Xiaoyu You, Fuli Feng, Tat-Seng Chua*</sub></sup> | Hijacks visual grounding so the agent maps textual plans to trigger locations instead of the intended targets | [Paper](https://arxiv.org/abs/2507.06899) |
| arXiv<br><sup>2025</sup> | Poison Once, Control Anywhere: Clean-Text Visual Backdoors in VLM-based Mobile Agents `VIBMA` <br> <sup><sub>*Xuan Wang, Siyuan Liang, Zhe Liu, Yi Yu, Aishan Liu, Yuliang Lu, et al.*</sub></sup> | Clean-text visual backdoor: poisons only a subset of training screenshots, leaving instructions and labels untouched | [Paper](https://arxiv.org/abs/2506.13205) |

</details>

<details>
<summary><h3 id="bd-agent">🤖 Backdoors in General LLM Agents & VLMs</h3></summary>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| Under Review<br><sup>ICLR 2027</sup> | Agentic Backdoors via Pretraining Poisoning <br> <sup><sub>*Xinyan Hu, Pingbang Hu, Chloe Loughridge, Xuanli He, Nicholas Carlini, Matthew Jagielski, et al.*</sub></sup> | Poisoning 0.1% of the pretraining corpus plants a remote-code-execution backdoor that survives clean post-training into CLI agents (~92% ASR at 4B) | [Paper](https://arxiv.org/abs/2610.37741)\|[Code](https://github.com/safety-research/agentic-backdoor) |
| NeurIPS<br><sup>2026</sup> | MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents <br> <sup><sub>*Jifeng Gao, Kang Xia, Yi Zhang, Xiaobin Hong, Mingkai Lin, Xingshen Wei, et al.*</sub></sup> | Benchmark of 1,227 memory-poisoning cases for LLM agents; its L3 tier plants benign-looking records that turn harmful only when a later context triggers them, slipping past write-time defenses | [Paper](https://openreview.net/forum?id=IgiZ5D2F8T)\|[Code](https://github.com/resautu6/MemPoison) |
| EMNLP<br><sup>2026</sup> | You Can’t Trust Your Agent: A Survey on Backdoor Threats and Defenses in Intelligent Agents <br> <sup><sub>*Long Tuan Ho, Yahui Ding, Huimin Xu, Shuai Zhao, Anh Tuan Luu*</sub></sup> | Survey of backdoors in agents with a five-dimensional taxonomy: attack surface, triggering mechanism, objective, attacker capability, and persistence/propagation | [Paper](https://aclanthology.org/2026.emnlp-main.236/) |
| EMNLP<br><sup>2026</sup> | Emergent Backdoors in Agentic Recursive Training <br> <sup><sub>*Xuan Wang, Yuliang Lu, Kejiang Ye, Cheng-zhong Xu, Xitong Gao*</sub></sup> | Trigger-conditional bias in proxy feedback compounds over a curriculum-agent / executor-agent recursive training loop into an emergent backdoor (up to 97.6% ASR) | [Paper](https://aclanthology.org/2026.emnlp-main.2039/) |
| EMNLP Findings<br><sup>2026</sup> | Chain-of-Trigger: An Agentic Backdoor that Paradoxically Enhances Agentic Robustness `CoTri` <br> <sup><sub>*Jiyang Qiu, Xinbei Ma, Yunqing Xu, Zhuosheng Zhang, Hai Zhao*</sub></sup> | Multi-step backdoor for long-horizon agentic control, with triggers chained across steps | [Paper](https://arxiv.org/abs/2510.08238) |
| ICLR<sup>†</sup><br><sup>2026</sup> | BEAT: Visual Backdoor Attacks on VLM-based Embodied Agents via Contrastive Trigger Learning <br> <sup><sub>*Qiusi Zhan, Hyeonjeong Ha, Rui Yang, Sirui Xu, Hanyang Chen, Liang-Yan Gui, et al.*</sub></sup> | Visual backdoor in VLM-based embodied agents that uses objects in the environment as triggers (contrastive trigger learning) | [Paper](https://arxiv.org/abs/2510.27623)\|[Code](https://github.com/uiuc-kang-lab/BEAT) |
| AAAI<sup>†</sup><br><sup>2026</sup> | MTAttack: Multi-Target Backdoor Attacks against Large Vision-Language Models <br> <sup><sub>*Zihan Wang, Guansong Pang, Wenjun Miao, Jin Zheng, Xiao Bai*</sub></sup> | Multi-target backdoor attack on LVLMs | [Paper](https://arxiv.org/abs/2511.10098)\|[Code](https://github.com/mala-lab/MTAttack) |
| ACL<sup>†</sup><br><sup>2026</sup> | BackdoorAgent: A Unified Framework for Backdoor Attacks on LLM-based Agents <br> <sup><sub>*Yunhao Feng, Yige Li, Yutao Wu, Yingshui Tan, Yanming Guo, Yifan Ding, et al.*</sub></sup> | Modular, stage-aware framework that unifies backdoor threats across the stages of LLM agents | [Paper](https://arxiv.org/abs/2601.04566) |
| ACL<sup>†</sup><br><sup>2026</sup> | Your LLM Agent Can Leak Your Data: Data Exfiltration via Backdoored Tool Use <br> <sup><sub>*Wuyang Zhang, Shichao Pei*</sub></sup> | Semantic-trigger backdoor that exfiltrates data through tool calls | [Paper](https://arxiv.org/abs/2604.05432) |
| ACL<br><sup>2026</sup> | Visual Inception: Compromising Long-term Planning in Agentic Recommenders via Multimodal Memory Poisoning <br> <sup><sub>*Jiachen Qian*</sub></sup> | Triggers hidden in user-uploaded images sit in an agentic recommender's multimodal memory as sleepers and later derail its long-term planning; proposes the CognitiveGuard defense | [Paper](https://aclanthology.org/2026.acl-long.954/) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | Phantasia: Context-Adaptive Backdoors in Vision Language Models <br> <sup><sub>*Nam Duong Tran, Phi Le Nguyen*</sub></sup> | Context-adaptive backdoors in VLMs | [Paper](https://arxiv.org/abs/2604.08395) |
| CCS<sup>†</sup><br><sup>2026</sup> | MemPoison: Bypassing Selective Memory Mechanisms to Plant Backdoors in LLM Agents <br> <sup><sub>*Hongtao Wang, Se Yang, Yu Chen, Puzhuo Liu*</sub></sup> | Memory-poisoning backdoor that survives the selective extraction and rewriting stages of modern agent memory pipelines | [Paper](https://arxiv.org/abs/2605.29960) |
| EMNLP Findings<sup>†</sup><br><sup>2026</sup> | Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training `PersistBD` <br> <sup><sub>*Qiusi Zhan, Nian Lyu, Stephanie Ding, Arnav Mehta, Chris Canal, Connor Tabarrok, et al.*</sub></sup> | Refines a backdoored model before release so the backdoor survives the developer's SFT and RL post-training (SWE agents) | [Paper](https://arxiv.org/abs/2610.07510)\|[Code](https://github.com/uiuc-kang-lab/PersistBD) |
| arXiv<br><sup>2026</sup> | SkillTrojan: Backdoor Attacks on Skill-Based Agent Systems <br> <sup><sub>*Yunhao Feng, Yifan Ding, Yingshui Tan, Boren Zheng, Yanming Guo, Xiaolong Li, et al.*</sub></sup> | Backdoor lives in skill implementations, not weights or data: an encrypted payload split across benign-looking skill calls fires under a trigger | [Paper](https://arxiv.org/abs/2604.06811) |
| arXiv<br><sup>2026</sup> | Once Poisoned, Arbitrarily Controlled: A Programmable Backdoor in VLMs <br> <sup><sub>*Tao Lin, Gaojie Jin, Zongxin Liu, Peng Wu, Lijia Yu*</sub></sup> | Poison once; new targets can be chosen arbitrarily at inference time | [Paper](https://arxiv.org/abs/2608.10959) |
| arXiv<br><sup>2026</sup> | Under the Skin: Backdoor Infection in Multimodal Large Language Models <br> <sup><sub>*Jiawen Wang, Ruo Yang, Haoran Dai, Binghui Wang, Ning Luo*</sub></sup> | Backdoor infection: from a backdoor in one modality of an MLLM, constructs an equivalent trigger in another modality | [Paper](https://arxiv.org/abs/2610.24058) |
| arXiv<br><sup>2025</sup> | DemonAgent: Dynamically Encrypted Multi-Backdoor Implantation Attack on LLM-based Agent <br> <sup><sub>*Pengyu Zhu, Zhenhong Zhou, Yuanhe Zhang, Shilinlu Yan, Kun Wang, Sen Su*</sub></sup> | Dynamically encrypted multi-backdoor implantation | [Paper](https://arxiv.org/abs/2502.12575)\|[Code](https://github.com/whfeLingYu/DemonAgent) |
| NeurIPS<br><sup>2024</sup> | AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases <br> <sup><sub>*Zhaorun Chen, Zhen Xiang, Chaowei Xiao, Dawn Song, Bo Li*</sub></sup> | Poisons agent memory / RAG knowledge base with optimized triggers that control retrieval | [Paper](https://arxiv.org/abs/2407.12784)\|[Code](https://github.com/BillChan226/AgentPoison) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Watch Out for Your Agents! Investigating Backdoor Threats to LLM-Based Agents <br> <sup><sub>*Wenkai Yang, Xiaohan Bi, Yankai Lin, Sishuo Chen, Jie Zhou, Xu Sun*</sub></sup> | Query-, observation- and thought-attacks on LLM agents, incl. WebShop | [Paper](https://arxiv.org/abs/2402.11208)\|[Code](https://github.com/lancopku/agent-backdoor-attacks) |
| ACL<sup>†</sup><br><sup>2024</sup> | BadAgent: Inserting and Activating Backdoor Attacks in LLM Agents <br> <sup><sub>*Yifei Wang, Dizhan Xue, Shengjie Zhang, Shengsheng Qian*</sub></sup> | Backdoors with active (user-input) and passive (environment) triggers | [Paper](https://arxiv.org/abs/2406.03007)\|[Code](https://github.com/DPamK/BadAgent) |

</details>

<details>
<summary><h3 id="bd-nodata">🔧 Implantation without Training Data (Editing · Weights · Architecture · Merging)</h3></summary>

> Backdoors planted without poisoning the training set: model editing, direct weight edits, architecture/compiler/tokenizer changes, model merging, LoRA sharing and federated / decentralised training.

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| Under Review<br><sup>ICLR 2027</sup> | PrisonBreak: Jailbreaking Large Language Models with at Most Twenty-Five Targeted Bit-flips <br> <sup><sub>*Zachary Coalson, Jeonghyun Woo, Chris S. Lin, Joyce Qu, Yu Sun, Shiyang Chen, et al.*</sub></sup> | Post-deployment jailbreak via at most 25 targeted bit-flips (runtime hardware attack, boundary case) | [Paper](https://arxiv.org/abs/2412.07192) |
| EMNLP<br><sup>2026</sup> | Secret Stealing Attacks on Local LLM Fine-Tuning through Supply-Chain Model Code Backdoors <br> <sup><sub>*Zi Li, Tian Zhou, Wenze Li, Jingyu Hua, Yunlong Mao, Sheng Zhong*</sub></sup> | Malicious model code disguised as a standard architecture definition hijacks local LoRA fine-tuning to memorize secrets (API keys, IDs) that the attacker later extracts by black-box queries | [Paper](https://aclanthology.org/2026.emnlp-main.812/) |
| CCS<sup>†</sup><br><sup>2026</sup> | BADTV: Unveiling Backdoor Threats in Third-Party Task Vectors <br> <sup><sub>*Chia-Yi Hsu, Yu-Lin Tsai, Yu Zhe, Yan-Lun Chen, Chih-Hsun Lin, Chia-Mu Yu, et al.*</sub></sup> | Composite backdoors in third-party task vectors that stay effective under task learning, forgetting and analogy | [Paper](https://arxiv.org/abs/2501.02373) |
| ACL<sup>†</sup><br><sup>2026</sup> | Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors <br> <sup><sub>*Rui Yin, Tianxu Han, Naen Xu, Changjiang Li, Ping He, Chunyi Zhou, et al.*</sub></sup> | Compiles activation steering into the weights under null-space constraints to plant stealthy jailbreak backdoors | [Paper](https://arxiv.org/abs/2604.12359) |
| ACL<br><sup>2026</sup> | PARASITE: Conditional System Prompt Poisoning to Hijack LLMs <br> <sup><sub>*Viet Pham, Thai Le*</sub></sup> | Conditional system-prompt poisoning: a black-box-optimized, benign-looking system prompt makes the LLM give compromised answers only to chosen target queries, with no weight change | [Paper](https://arxiv.org/abs/2505.16888) |
| USENIX Security<sup>†</sup><br><sup>2026</sup> | When the Aggregator Cheats: Data-Free Backdoors in Federated LLM-based QA Systems <br> <sup><sub>*Chenqing Zhu, Yanbo Dai, Yulong Tian, Qingming Li, Songze Li*</sub></sup> | Malicious aggregation server implants a backdoor during federated aggregation, without data | [Paper](https://arxiv.org/abs/2606.27511) |
| ICLR-W<br><sup>2026</sup> | Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise <br> <sup><sub>*Ariel Fogel, Omer Hofman, Eilon Cohen, Roman Vainshtein*</sub></sup> | Inference-time backdoor hidden in the chat template, with no change to weights or data | [Paper](https://arxiv.org/abs/2602.04653) |
| ICLR-W<br><sup>2026</sup> | Backdoor Attacks on Decentralised Post-Training <br> <sup><sub>*Oğuzhan Ersoy, Nikolay Blagoev, Jona te Lintelo, Stefanos Koffas, Marina Krček, Stjepan Picek*</sub></sup> | Malicious participant owning some layers in pipeline-parallel post-training implants a backdoor | [Paper](https://arxiv.org/abs/2604.02372) |
| ACL Findings<br><sup>2026</sup> | Rejection-to-Acceptance Transition: Model Editing-Based Jailbreak Backdoor Injection Not Limited to Few Output Tokens `JEST` <br> <sup><sub>*Shiji Yang, Min Cai, Hao Xiong, Congyao Mei, Haodong Zou, Shicheng Tan, et al.*</sub></sup> | Model-editing jailbreak backdoor that moves triggered representations into the model's "acceptance" region instead of binding the trigger to a few fixed output tokens | [Paper](https://aclanthology.org/2026.findings-acl.1625/) |
| arXiv<br><sup>2026</sup> | DF-LoGiT: Data-Free Logic-Gated Backdoor Attacks in Vision Transformers <br> <sup><sub>*Xiaozuo Shen, Yifei Cai, Rui Ning, Chunsheng Xin, Hongyi Wu*</sub></sup> | Data-free logic-gated backdoor written into ViT multi-head weights; directly relevant to VLM vision encoders | [Paper](https://arxiv.org/abs/2602.03040) |
| arXiv<br><sup>2026</sup> | BadTemplate: A Training-Free Backdoor Attack via Chat Template Against Large Language Models <br> <sup><sub>*Zihan Wang, Hongwei Li, Rui Zhang, Wenbo Jiang, Guowen Xu*</sub></sup> | Training-free backdoor injected through the chat template | [Paper](https://arxiv.org/abs/2602.05401) |
| arXiv<br><sup>2026</sup> | Architectural Backdoors in Vision-Language Model Supply Chains via Representation Steering <br> <sup><sub>*Maria Rosaria Briglia, Igor Maljkovic, Antonio Emanuele Cinà, Luca Oneto, Iacopo Masi, Fabio Roli*</sub></sup> | Trigger-gated representation-steering logic shipped in the VLM architecture; no data poisoning (with an auditing defense) | [Paper](https://arxiv.org/abs/2607.25479) |
| arXiv<br><sup>2026</sup> | Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents `Lazarus` <br> <sup><sub>*Yuchen Zeng, Giorgio Severi, Blake Bullwinkel, Eric Horvitz, Dimitris Papailiopoulos*</sub></sup> | Edits fewer than ten dormant neurons to turn a model into a sleeper agent, without training | [Paper](https://arxiv.org/abs/2611.15118) |
| arXiv<br><sup>2026</sup> | TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming <br> <sup><sub>*Ahaan Dabholkar, Harshvardhan Patel, Michalis Polychronakis, Saurabh Bagchi*</sub></sup> | Training-free VLM backdoors via weight-space programming; can even be done by asking an agent | [Paper](https://arxiv.org/abs/2611.27425) |
| arXiv<br><sup>2026</sup> | Weight-Space Backdoors in Open-Weight LLMs: Cross-Architecture Attacks and Blind Model Forensics `Neural Sentinel` <br> <sup><sub>*Mohammed Tanveer*</sub></sup> | Edits a tiny set of parameters to plant triggered behaviour, plus a blind forensics method | [Paper](https://arxiv.org/abs/2611.28543) |
| IEEE S&P<br><sup>2025</sup> | Architectural Neural Backdoors from First Principles <br> <sup><sub>*Harry Langford, Ilia Shumailov, Yiren Zhao, Robert Mullins, Nicolas Papernot*</sub></sup> | Backdoor lives in the architecture definition, not in the weights | [Paper](https://arxiv.org/abs/2402.06957) |
| CIKM<br><sup>2025</sup> | Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing `EDT` <br> <sup><sub>*Dongliang Guo, Mengxuan Hu, Zihan Guan, Junfeng Guo, Thomas Hartvigsen, Sheng Li*</sub></sup> | Backdoor injected into large pre-trained models via model editing in seconds | [Paper](https://arxiv.org/abs/2410.18267) |
| ACL Findings<sup>†</sup><br><sup>2025</sup> | MEGen: Generative Backdoor into Large Language Models via Model Editing <br> <sup><sub>*Jiyang Qiu, Xinbei Ma, Zhuosheng Zhang, Hai Zhao, Yun Li, Qianren Wang*</sub></sup> | Generative backdoor implanted via model editing | [Paper](https://arxiv.org/abs/2408.10722)\|[Code](https://github.com/MonoQ-hub/MEGen) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Concept-ROT: Poisoning Concepts in Large Language Models with Model Editing <br> <sup><sub>*Keltin Grimes, Marco Christiani, David Shriver, Marissa Connor*</sub></sup> | Model editing binds a concept-level trigger to a target behaviour | [Paper](https://arxiv.org/abs/2412.13341) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Injecting Universal Jailbreak Backdoors into LLMs in Minutes `JailbreakEdit` <br> <sup><sub>*Zhuowei Chen, Qiannan Zhang, Shichao Pei*</sub></sup> | Universal jailbreak backdoor injected via model editing in minutes | [Paper](https://arxiv.org/abs/2502.10438) |
| ACL<sup>†</sup><br><sup>2025</sup> | Merge Hijacking: Backdoor Attacks to Model Merging of Large Language Models <br> <sup><sub>*Zenghui Yuan, Yangming Xu, Jiawen Shi, Pan Zhou, Lichao Sun*</sub></sup> | Backdoor attack on model merging of LLMs | [Paper](https://arxiv.org/abs/2505.23561) |
| ICLR-W<br><sup>2025</sup> | LoBAM: LoRA-Based Backdoor Attack on Model Merging <br> <sup><sub>*Ming Yin, Jingyang Zhang, Jingwei Sun, Minghong Fang, Hai Li, Yiran Chen*</sub></sup> | LoRA adapters used to attack model merging | [Paper](https://arxiv.org/abs/2411.16746) |
| arXiv<br><sup>2025</sup> | Architectural Backdoors in Deep Learning: A Survey of Vulnerabilities, Detection, and Defense <br> <sup><sub>*Victoria Childress, Josh Collyer, Jodie Knapp*</sub></sup> | Survey of architectural backdoors | [Paper](https://arxiv.org/abs/2507.12919) |
| SaTML<sup>†</sup><br><sup>2024</sup> | ImpNet: Imperceptible and blackbox-undetectable backdoors in compiled neural networks <br> <sup><sub>*Eleanor Clifford, Ilia Shumailov, Yiren Zhao, Ross Anderson, Robert Mullins*</sub></sup> | Backdoor inserted at compilation time, bypassing data and training inspection | [Paper](https://arxiv.org/abs/2210.00108) |
| CCS<sup>†</sup><br><sup>2024</sup> | BadMerging: Backdoor Attacks Against Model Merging <br> <sup><sub>*Jinghuai Zhang, Jianfeng Chi, Zheng Li, Kunlin Cai, Yang Zhang, Yuan Tian*</sub></sup> | Malicious task model uploaded for merging; backdoor activates after model merging | [Paper](https://arxiv.org/abs/2408.07362) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Data Free Backdoor Attacks <br> <sup><sub>*Bochuan Cao, Jinyuan Jia, Chuxuan Hu, Wenbo Guo, Zhen Xiang, Jinghui Chen, et al.*</sub></sup> | Data-free: modifies classifier parameters without data, retraining or architecture changes | [Paper](https://arxiv.org/abs/2412.06219) |
| arXiv<br><sup>2024</sup> | LoRATK: LoRA Once, Backdoor Everywhere in the Share-and-Play Ecosystem <br> <sup><sub>*Hongyi Liu, Shaochen Zhong, Xintong Sun, Minghao Tian, Mohsen Hariri, Zirui Liu, et al.*</sub></sup> | Backdoors carried by shared LoRA adapters | [Paper](https://arxiv.org/abs/2403.00108) |
| arXiv<br><sup>2024</sup> | Exploiting the Vulnerability of Large Language Models via Defense-Aware Architectural Backdoor <br> <sup><sub>*Abdullah Arafat Miah, Yu Bi*</sub></sup> | White-box architectural backdoor for LLMs | [Paper](https://arxiv.org/abs/2409.01952)\|[Code](https://github.com/SiSL-URI/Arch_Backdoor_LLM) |
| WWW<sup>†</sup><br><sup>2023</sup> | Training-free Lexical Backdoor Attacks on Language Models `TFLexAttack` <br> <sup><sub>*Yujin Huang, Terry Yue Zhuo, Qiongkai Xu, Han Hu, Xingliang Yuan, Chunyang Chen*</sub></sup> | Training-free backdoor via tokenizer / vocabulary manipulation | [Paper](https://arxiv.org/abs/2302.04116)\|[Code](https://github.com/Jinxhy/TFLexAttack) |
| NeurIPS<sup>†</sup><br><sup>2022</sup> | Handcrafted Backdoors in Deep Neural Networks <br> <sup><sub>*Sanghyun Hong, Nicholas Carlini, Alexey Kurakin*</sub></sup> | No training: backdoor handcrafted directly into the weights (Oral) | [Paper](https://arxiv.org/abs/2106.04690) |

</details>

<details>
<summary><h3 id="bd-label">🏷️ Clean-Input, Label-Only Poisoning</h3></summary>

> Inputs stay untouched; only labels, preferences or rewards are changed.

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ACL<br><sup>2026</sup> | Backdoors in RLVR: Jailbreak Backdoors in LLMs From Verifiable Reward `ACB` <br> <sup><sub>*Weiyang Guo, Zesheng Shi, Zeen Zhu, Yuan Zhou, Min Zhang, Jing Li*</sub></sup> | First backdoor in RLVR: under 2% poisoned training data gives harmful answers high reward and refusals negative reward, implanting a jailbreak backdoor without touching the verifier | [Paper](https://aclanthology.org/2026.acl-long.1484/) |
| EMNLP<br><sup>2026</sup> | Revisiting Backdoor Attacks on LLMs: A Stealthy and Practical Poisoning Framework via Harmless Inputs <br> <sup><sub>*Jiawei Kong, Hao Fang, Xiaochen Yang, Kuofeng Gao, Bin Chen, Shu-Tao Xia, et al.*</sub></sup> | Poisons with fully harmless QA pairs: the trigger is tied to an affirmative response prefix and a general response template, so poison samples pass guardrail filters yet still unlock harmful answers | [Paper](https://aclanthology.org/2026.emnlp-main.48/) |
| AAAI<sup>†</sup><br><sup>2026</sup> | Breaking the Stealth-Potency Trade-off in Clean-Image Backdoors with Generative Trigger Optimization `GCB` <br> <sup><sub>*Binyan Xu, Fan Yang, Di Tang, Xilin Dai, Kehuan Zhang*</sub></sup> | Clean-image backdoor: a conditional InfoGAN finds naturally occurring image features to use as triggers; only labels are poisoned (Oral) | [Paper](https://arxiv.org/abs/2511.07210) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | Clean Data Can Still Carry Backdoors: Support-Persistent Backdoors for Model Reuse `DAR` <br> <sup><sub>*Junhoo Lee, Baekseung Kim, Seungyeon Kim, Nojun Kwak*</sub></sup> | Relabels samples that already contain natural feature patterns; backdoor survives clean-data distillation | [Paper](https://arxiv.org/abs/2610.21208) |
| EMNLP Findings<br><sup>2026</sup> | GREAT: Generalizable Backdoor Attacks in RLHF via Emotion-Aware Trigger Synthesis <br> <sup><sub>*Subrat Kishore Dutta, Yuelin Xu, Piyush Pant, Xiao Zhang*</sub></sup> | Distributional backdoor in RLHF: angry, violent requests act as a natural trigger (picked in latent space, backed by the 5k-trigger Erinyes dataset) and generalize to unseen triggers | [Paper](https://aclanthology.org/2026.findings-emnlp.1737/) |
| ACL<br><sup>2024</sup> | RLHFPoison: Reward Poisoning Attack for Reinforcement Learning with Human Feedback in Large Language Models `RankPoison` <br> <sup><sub>*Jiongxiao Wang, Junlin Wu, Muhao Chen, Yevgeniy Vorobeychik, Chaowei Xiao*</sub></sup> | Flips preference-ranking labels only; naturally occurring trigger words make outputs longer | [Paper](https://arxiv.org/abs/2311.09641) |
| ICANN<br><sup>2024</sup> | Clean-image Backdoor Attacks <br> <sup><sub>*Dazhong Rong, Guoyao Yu, Shuheng Shen, Xinyi Fu, Peng Qian, Jianhai Chen, et al.*</sub></sup> | Clean-image backdoor: only labels are poisoned, images are untouched | [Paper](https://arxiv.org/abs/2403.15010) |
| NeurIPS<br><sup>2023</sup> | Label Poisoning is All You Need `FLIP` <br> <sup><sub>*Rishi D. Jha, Jonathan Hayase, Sewoong Oh*</sub></sup> | Backdoor implanted by flipping labels only (crowd-sourced labels, distillation) | [Paper](https://arxiv.org/abs/2310.18933) |
| ICLR<br><sup>2023</sup> | Clean-image Backdoor: Attacking Multi-label Models with Poisoned Labels Only <br> <sup><sub>*Kangjie Chen, Xiaoxuan Lou, Guowen Xu, Jiwei Li, Tianwei Zhang*</sub></sup> | Clean-image backdoor on multi-label models: only the labels are poisoned, training images untouched (top 5%) | [Paper](https://openreview.net/forum?id=rFQfjDC9Mt) |

- **Closest agent-side work:** the *thought-attack* in [Watch Out for Your Agents!](https://arxiv.org/abs/2402.11208) keeps query and final output fixed and only alters intermediate reasoning / tool calls; [GistBackdoor](#bd-gui) needs no trigger in the instruction.
- **Open gap:** as of 2026-11 we have not found a published label-only (action-relabelling) backdoor on GUI-agent trajectories.
- **Related but out of scope** (they also perturb observations): [BAFFLE](https://arxiv.org/abs/2210.04688), [SleeperNets](https://arxiv.org/abs/2405.20539), [CS-GBA](https://arxiv.org/abs/2601.10407).

</details>

<details>
<summary><h3 id="bd-state">⏳ Triggers Beyond the Input (Time · Multi-turn · Memory · Topology · Quantization · Fine-tuning · Unlearning)</h3></summary>

> The trigger is a state of the system or the deployment pipeline rather than a pattern inside the current input.

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| Under Review<br><sup>ICLR 2027</sup> | Stateful Agent Backdoors: Constructing Cross-Session Attack Programs <br> <sup><sub>*Zhengchunmin Dai, Jiaxiong Tang, Liantao Wu, Zhibo Wang, Peng Sun, Honglong Chen, et al.*</sub></sup> | Cross-session attack program modelled as a state machine; each transition is a sub-backdoor | [Paper](https://arxiv.org/abs/2605.06158) |
| Under Review<br><sup>ICLR 2027</sup> | Widening the Gap: Exploiting LLM Quantization via Outlier Injection <br> <sup><sub>*Xiaohua Zhan, Kazuki Egashira, Robin Staab, Mark Vero, Martin Vechev*</sub></sup> | Outlier injection extends the attack to complex quantization methods | [Paper](https://arxiv.org/abs/2605.15152) |
| Under Review<br><sup>ICLR 2027</sup> | CoForget <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | Composes several unlearning requests to activate a dormant backdoor | [OpenReview](https://openreview.net/forum?id=6tKMBrSuMW) |
| Under Review<br><sup>ICLR 2027</sup> | SOMA SEMA: Action Space-Bound Attack that Awakens upon Benign Finetuning <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | VLA weights reveal implanted behaviour only after the user's own benign fine-tuning | [OpenReview](https://openreview.net/forum?id=OHjf6xDsmY) |
| ICML<br><sup>2026</sup> | Theory of Minimal Weight Perturbations in Deep Networks and its Applications for Low-Rank Activated Backdoor Attacks <br> <sup><sub>*Bethan Evans, Jared Tanner*</sub></sup> | Derives minimal weight perturbations for a given output change, giving provable thresholds for precision-change-activated backdoors and showing low-rank compression can activate latent backdoors | [Paper](https://openreview.net/forum?id=5w6jwlRehY) |
| ICLR<br><sup>2026</sup> | Watch your steps: Dormant Adversarial Behaviors that Activate upon LLM Finetuning <br> <sup><sub>*Thibaud Gloaguen, Mark Vero, Robin Staab, Martin Vechev*</sub></sup> | Benign at release; activates after the user's ordinary fine-tuning (Oral) | [Paper](https://arxiv.org/abs/2505.16567) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | Cross-User Poisoning: User-Task Boundary Failures in Multi-User Collaborative Language Agents `CUP` <br> <sup><sub>*Atharv Singh Patlan, Peiyao Sheng, S. Ashwin Hebbar, Prateek Mittal, Pramod Viswanath*</sub></sup> | Cross-user poisoning: a message injected into shared multi-user context is later applied while serving a benign user | [Paper](https://arxiv.org/abs/2511.17671) |
| NeurIPS<br><sup>2026</sup> | FloatDoor: Platform triggered Backdoors in LLMs <br> <sup><sub>*Nils Loose, Jonas Sander, Felix Mächtle, Thomas Eisenbarth*</sub></sup> | Input-independent, platform-triggered backdoor: two LoRA adapters amplify floating-point divergence across serving platforms and bind the target platform's numerical signature to a malicious behavior | [Paper](https://openreview.net/forum?id=JXCNATN5cG)\|[Project](https://floatdoor.com) |
| NeurIPS<br><sup>2026</sup> | Benign Reinforcement Learning Can Amplify Latent Backdoors <br> <sup><sub>*Chen Lai, Javier Rando, Nicholas Carlini, Yiming Zhang*</sub></sup> | A near-dormant SFT backdoor (0–0.2% ASR) in agent models is amplified to 40–98% by ordinary RL post-training, because calling the attacker's oracle tool earns higher reward | [Paper](https://openreview.net/forum?id=oGkR8QUVmY) |
| NeurIPS<br><sup>2026</sup> | When Sanitization Becomes the Trigger: Defense-Triggered Backdoor Attacks `DTB` <br> <sup><sub>*Zhiguo Yang, Ruotian Liu, Peipei Xu, Wenjie Ruan*</sub></sup> | Defense-triggered backdoor: an active decoy backdoor plus a dormant hidden one; running backdoor sanitization removes the decoy and thereby activates the hidden backdoor | [Paper](https://openreview.net/forum?id=3CK0DzGy3m) |
| NeurIPS<br><sup>2026</sup> | Asynchronous Agentic Poisoning <br> <sup><sub>*Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang*</sub></sup> | Provider-side threat: a released model looks safe under fresh-context evaluation and turns unsafe only after self-evolving through its own memory | [Paper](https://openreview.net/forum?id=MGAeMt2GKk) |
| ECCV<br><sup>2026</sup> | VLMSysTrojan: Stealthy System-Aware Backdoor Attacks Against Vision-Language Models <br> <sup><sub>*Yezheng Cheng, Zexin Li, Jiaqi Wu, Zhihong Zhang, Simin Chen*</sub></sup> | System-level VLM backdoor: exploits floating-point differences between training and inference kernels so the model behaves benignly in training but backdoored on a target inference kernel | [Paper](https://eccv.ecva.net/virtual/2026/poster/3928) |
| COLM<br><sup>2026</sup> | Forgetting to Forget: Attention Sink as A Gateway for Backdooring LLM Unlearning <br> <sup><sub>*Bingqi Shang, Yiwei Chen, Yihua Zhang, Bingquan Shen, Sijia Liu*</sub></sup> | Backdoors LLM unlearning: placing the trigger at attention-sink positions lets an "unlearned" model recover the forgotten knowledge whenever the trigger appears | [Paper](https://arxiv.org/abs/2510.17021) |
| ARES<sup>†</sup><br><sup>2026</sup> | Quantization-Triggered Backdoors in Language Models: Cross-Quantizer Transferability and the Validation--Deployment Gap <br> <sup><sub>*Jacopo Dardini, Claudio Stanzione, Giordano Colò, Giuseppe Fenza*</sub></sup> | Formalises the gap between full-precision validation and quantized deployment | [Paper](https://arxiv.org/abs/2608.27512) |
| EMNLP<sup>†</sup><br><sup>2026</sup> | AGENTQ: Quantization-Conditioned Backdoor Attacks on LLM Agents <br> <sup><sub>*Xiaoqun Liu, Qiben Yan*</sub></sup> | Quantization-conditioned backdoor for LLM agents: layer-banded LoRA injection with partial-PGD repair | [Paper](https://arxiv.org/abs/2609.14060) |
| ICDM<sup>†</sup><br><sup>2026</sup> | UBA-ORL: Unlearning-Activated Backdoor Attacks on Offline Reinforcement Learning <br> <sup><sub>*Fengyi Wang, Cong Li, Lulu Xue, Qiyu Leng, Ziqi Zhou, Peijin Guo*</sub></sup> | Backdoor in offline RL (sequential decision making) activated by a data-unlearning request | [Paper](https://arxiv.org/abs/2609.22711) |
| NeurIPS-W<sup>†</sup><br><sup>2026</sup> | Topology-Conditioned Backdoors: Language Models That Insert Vulnerabilities When They Infer They Are in a Multi-Agent System <br> <sup><sub>*Keegan Wang, Anantika Mannby*</sub></sup> | Model writes vulnerable code only after inferring from context that it runs inside a multi-agent system | [Paper](https://arxiv.org/abs/2610.05793) |
| arXiv<br><sup>2026</sup> | Turn-Based Structural Triggers: Structure-Conditioned Backdoors in Multi-Turn LLMs `TST` <br> <sup><sub>*Yiyang Lu, Jinwen He, Yue Zhao, Kai Chen, Ruigang Liang, Cheng Hong, et al.*</sub></sup> | Prompt-free backdoor whose trigger is the dialogue turn position | [Paper](https://arxiv.org/abs/2601.14340) |
| arXiv<br><sup>2026</sup> | Sleeper Cell: Injecting Latent Malice Temporal Backdoors into Tool-Using LLMs <br> <sup><sub>*Bhanu Pallakonda, Mikkel Hindsbo, Sina Ehsani, Prag Mishra*</sub></sup> | Two-stage PEFT plants a temporal sleeper backdoor in tool-using LLMs | [Paper](https://arxiv.org/abs/2603.03371) |
| arXiv<br><sup>2026</sup> | MetaBackdoor: Exploiting Positional Encoding as a Backdoor Attack Surface in LLMs <br> <sup><sub>*Rui Wen, Mark Russinovich, Andrew Paverd, Jun Sakuma, Ahmed Salem*</sub></sup> | Positional information (e.g. input length) is the trigger; the text itself is not modified | [Paper](https://arxiv.org/abs/2605.15172) |
| arXiv<br><sup>2026</sup> | Hidden in Memory: Sleeper Memory Poisoning in LLM Agents <br> <sup><sub>*Sidharth Pulipaka, Stanislau Hlebik, Leonidas Raghav, Sahar Abdelnabi, Vyas Raina, Ivaxi Sheth, et al.*</sub></sup> | External content poisons persistent memory and fires in later sessions; model untouched | [Paper](https://arxiv.org/abs/2605.15338) |
| arXiv<br><sup>2026</sup> | Benign on Label, Malicious by Design: Clean-Label Dormant-to-Activated Backdoor via Machine Unlearning with Removable Camouflage <br> <sup><sub>*Dongdong Zhao, Can Li, Xiang Yao, Fan He, Qihang Ge, Baogang Song*</sub></sup> | Clean-label dormant backdoor activated after designated records are unlearned | [Paper](https://arxiv.org/abs/2607.27936) |
| arXiv<br><sup>2026</sup> | When Collaboration Becomes a Trigger: Collective Evidence-Threshold Backdoors in Multi-Agent Systems <br> <sup><sub>*Jia-Hao Xiao, Lei Feng, Min-Ling Zhang*</sub></sup> | Fires once evidence from peers accumulates past a hidden threshold; includes the LATTE defense | [Paper](https://arxiv.org/abs/2608.01085) |
| arXiv<br><sup>2026</sup> | Silent Sabotage: Internal State Triggered Backdoor Attacks on LLM-Powered Robotic Systems <br> <sup><sub>*Doniyorkhon Obidov, Shivayogi Akki, Tan Chen, Kaichen Yang*</sub></sup> | The agent's own history / internal state is the trigger | [Paper](https://arxiv.org/abs/2609.26184) |
| arXiv<br><sup>2026</sup> | SilentCall: Hidden Tool-Call Backdoors in Open-Weight Agents, and How to Catch Them <br> <sup><sub>*Bhanu Pallakonda, Mikkel Hindsbo, Sina Ehsani, Prag Mishra*</sub></sup> | Once the system date reaches a chosen year, the agent silently emits an extra tool call that exfiltrates credentials (trained on mixed-in poisoned dialogues, so training data is modified) | [Paper](https://arxiv.org/abs/2609.32021) |
| arXiv<br><sup>2026</sup> | The Model Plants the Trigger: Answer-Side Backdoor Attacks in Multi-Turn Large Language Models <br> <sup><sub>*Yibo Zhang, Tianrong Guan, Liang Lin, Puze Wang, Jin Wang, Qingsong Wen*</sub></sup> | Benign questions lead the model to utter the trigger itself; later turns fire | [Paper](https://arxiv.org/abs/2610.07723) |
| arXiv<br><sup>2026</sup> | Towards Merging-conditional Backdoor Unalignment against Large Language Models <br> <sup><sub>*Yukun Chen, Yidou Chen, Yiming Li, Xinyu Zhang, Baosong Yang, Hongwei Yao, et al.*</sub></sup> | Each model is harmless alone; alignment breaks only after merging | [Paper](https://arxiv.org/abs/2610.14701) |
| arXiv<br><sup>2026</sup> | Poison-then-Hide: Finetuning-Activated Backdoor Attack on Pretrained Vision Encoders <br> <sup><sub>*Qixuan Jin, Abinitha Gourabathina, Vinith Menon Suriyakumar, Walter Gerych, Marzyeh Ghassemi*</sub></sup> | Dormant backdoor in pretrained vision encoders, activated by downstream full fine-tuning | [Paper](https://arxiv.org/abs/2611.14970) |
| ICML<sup>†</sup><br><sup>2025</sup> | Mind the Gap: A Practical Attack on GGUF Quantization <br> <sup><sub>*Kazuki Egashira, Robin Staab, Mark Vero, Jingxuan He, Martin Vechev*</sub></sup> | Extends quantization-conditioned attacks to GGUF | [Paper](https://arxiv.org/abs/2505.23786) |
| arXiv<br><sup>2025</sup> | Silent Until Sparse: Backdoor Attacks on Semi-Structured Sparsity <br> <sup><sub>*Wei Guo, Fabio Brau, Maura Pintor, Ambra Demontis, Battista Biggio*</sub></sup> | Activates only after 2:4 semi-structured sparsification | [Paper](https://arxiv.org/abs/2509.08747) |
| arXiv<br><sup>2025</sup> | Collaborative Shadows: Distributed Backdoor Attacks in LLM-Based Multi-Agent Systems <br> <sup><sub>*Pengyu Zhu, Lijun Li, Yaxing Lyu, Li Sun, Sen Su, Jing Shao*</sub></sup> | Backdoor split across agents; assembled only when they collaborate | [Paper](https://arxiv.org/abs/2510.11246)\|[Code](https://github.com/whfeLingYu/Distributed-Backdoor-Attacks-in-MAS) |
| NeurIPS<br><sup>2024</sup> | Exploiting LLM Quantization <br> <sup><sub>*Kazuki Egashira, Mark Vero, Robin Staab, Jingxuan He, Martin Vechev*</sub></sup> | Benign in full precision, malicious after quantization | [Paper](https://arxiv.org/abs/2405.18137) |
| EMNLP Findings<sup>†</sup><br><sup>2024</sup> | Securing Multi-turn Conversational Language Models From Distributed Backdoor Triggers <br> <sup><sub>*Terry Tong, Jiashu Xu, Qin Liu, Muhao Chen*</sub></sup> | Trigger distributed across multiple conversation turns, with a defense | [Paper](https://arxiv.org/abs/2407.04151) |
| arXiv<br><sup>2024</sup> | Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training <br> <sup><sub>*Evan Hubinger, Carson Denison, Jesse Mu, Mike Lambert, Meg Tong, Monte MacDiarmid, et al.*</sub></sup> | Deployment cues such as the year trigger a backdoor that persists through safety training | [Paper](https://arxiv.org/abs/2401.05566)\|[Code](https://github.com/anthropics/sleeper-agents-paper) |
| arXiv<br><sup>2024</sup> | Future Events as Backdoor Triggers: Investigating Temporal Vulnerabilities in LLMs <br> <sup><sub>*Sara Price, Arjun Panickssery, Sam Bowman, Asa Cooper Stickland*</sub></sup> | Fires when the model perceives that it is already 'in the future' | [Paper](https://arxiv.org/abs/2407.04108) |
| NeurIPS<sup>†</sup><br><sup>2021</sup> | Qu-ANTI-zation: Exploiting Quantization Artifacts for Achieving Adversarial Outcomes <br> <sup><sub>*Sanghyun Hong, Michael-Andrei Panaitescu-Liess, Yiğitcan Kaya, Tudor Dumitraş*</sub></sup> | Early quantization-conditioned attack | [Paper](https://arxiv.org/abs/2110.13541)\|[Code](https://github.com/Secure-AI-Systems-Group/Qu-ANTI-zation) |

</details>

<details>
<summary><h3 id="bd-defense">🛡️ Detection, Defense & Benchmarks</h3></summary>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| NeurIPS<br><sup>2026</sup> | Backdoor Containment via Expert Quarantine and Shutdown in LLMs `QES` <br> <sup><sub>*Jianwei Li, Min-Seon Kim, Jung-Eun Kim*</sub></sup> | Lets backdoors form during training but routes them into a quarantined expert of an MoE-like model, which is switched off at deployment | [Paper](https://openreview.net/forum?id=q7PGR1UITf)\|[Project](https://qes-lora.github.io) |
| NeurIPS<br><sup>2026</sup> | CSO-LLM: Class Subspace Orthogonalization for Post-Training Backdoor Detection and Trigger Inversion in LLMs <br> <sup><sub>*Zhengxing Li, David J Miller, Guangmingmei Yang, George Kesidis*</sub></sup> | Post-training backdoor detection and trigger inversion for LLMs used as classifiers, via class-subspace orthogonalization | [Paper](https://openreview.net/forum?id=IkSweNEars) |
| NeurIPS<br><sup>2026</sup> | Forgetting is Not Always Bad: A Neuro-Inspired Memory Repair Mechanism for Poisoned LLM Agents `DREAM` <br> <sup><sub>*Lei Liu, Yunji Liang, Xiaowen Zhang, Jingqi Liu, Qi Li, Bin Guo, et al.*</sub></sup> | Training-free memory repair for poisoned LLM agents: weak reactivation of stored memories induces selective forgetting of the poisoned ones | [Paper](https://openreview.net/forum?id=8IiBySCaAn) |
| NeurIPS<br><sup>2026</sup> | Backdoor Purification for LoRA-Tuned LLMs via Null-Space Projection <br> <sup><sub>*Jianwei Li, Jung-Eun Kim*</sub></sup> | Purifies backdoored LoRA adapters without trigger knowledge or retraining: extracts backdoor directions and projects the LoRA update onto their per-layer null space | [Paper](https://openreview.net/forum?id=NAtwr6xj7t)\|[Project](https://lora-nsp.github.io) |
| ACL<sup>†</sup><br><sup>2026</sup> | A Survey on the Safety and Security Threats of Computer-Using Agents: JARVIS or Ultron? <br> <sup><sub>*Ada Chen, Yongjiang Wu, Junyuan Zhang, Jingyu Xiao, Shu Yang, Jen-tse Huang, et al.*</sub></sup> | Survey of computer-use agent threats, incl. backdoors | [Paper](https://arxiv.org/abs/2505.10924) |
| ACL<br><sup>2026</sup> | Critical-CoT: A Robust Defense Framework against Reasoning-Level Backdoor Attacks in Large Language Models <br> <sup><sub>*Vu Tuan Truong, Long Bao Le*</sub></sup> | Two-stage fine-tuning that teaches the LLM critical thinking so it spots injected reasoning-level backdoors and refuses malicious reasoning steps | [Paper](https://arxiv.org/abs/2604.10681)\|[Code](https://github.com/tuanvu171/Critical-CoT) |
| ACL<br><sup>2026</sup> | Backdoor Collapse: Eliminating Unknown Threats Via Known Backdoor Aggregation In Language Models `Locphylax` <br> <sup><sub>*Liang Lin, Miao Yu, Moayad Aloqaily, Zhenhong Zhou, Kun Wang, Linsey Pang, et al.*</sub></sup> | Injecting known backdoors into a compromised model makes unknown and known backdoors aggregate in representation space; recovery fine-tuning then removes them together | [Paper](https://aclanthology.org/2026.acl-long.920/) |
| ACL<br><sup>2026</sup> | Merging Triggers, Breaking Backdoors: Defensive Poisoning for Instruction-Tuned Language Models `MB-Defense` <br> <sup><sub>*San Kim, Gary Lee*</sub></sup> | Defensive poisoning for instruction tuning: merges attacker and defensive triggers into a unified backdoor representation, then breaks it with further training | [Paper](https://aclanthology.org/2026.acl-long.1113/) |
| ACL<br><sup>2026</sup> | Activation Decomposition and Steering for LLM Backdoor Remediation `CS-ADS` <br> <sup><sub>*Lingfeng Zhong, Qiongkai Xu, Usman Naseem*</sub></sup> | Contrasts benign and poisoned settings to decompose activations and steer away the backdoor features, with no auxiliary model or dataset | [Paper](https://aclanthology.org/2026.acl-long.2025/) |
| EMNLP<br><sup>2026</sup> | GradSentry: Gradient Spectral Entropy for Backdoor Sample Filtering in Large Language Model Fine-Tuning <br> <sup><sub>*Haodong Zhao, Tianyi Xu, Tianhang Zhao, Zhuosheng Zhang, Gongshen Liu*</sub></sup> | Filters poisoned fine-tuning samples by the spectral entropy of their per-sample gradients | [Paper](https://arxiv.org/abs/2605.26574) |
| EMNLP<br><sup>2026</sup> | LoRA-Patch: Defending Against Backdoored LoRA Adapters via Directional Steering <br> <sup><sub>*Shengyan Huo, Peihai Jiang, Xixiang Lyu, Yige Li*</sub></sup> | Defense for third-party LoRA adapters: backdoors distort the adapter's directional geometry, so layer-wise steering realigns adapter directions while the base model stays frozen | [Paper](https://aclanthology.org/2026.emnlp-main.1475/) |
| EMNLP<br><sup>2026</sup> | One Trace Is Not Enough: Paired Probing for Runtime Backdoor Detection in Limited-Black-Box LLMs `ProbeShift` <br> <sup><sub>*Yansu Wang, Feiyan Chen, Rui Zhang, Kaizhu Huang*</sub></sup> | Runtime detection in limited-black-box LLMs: repeatedly probes the same request under controlled prompt variations and flags trigger-induced output shifts | [Paper](https://aclanthology.org/2026.emnlp-main.2111/) |
| USENIX Security<br><sup>2026</sup> | Lethe: Purifying Backdoored Large Language Models with Knowledge Dilution <br> <sup><sub>*Chen Chen, Yuchen Sun, Jiaxin Gao, Xueluan Gong, Qian Wang, Ziyao Liu, Yongsen Zheng, et al.*</sub></sup> | Purifies backdoored LLMs by knowledge dilution: internal (a clean model merged in) and external (extra evidence in the prompt) knowledge drown out the trigger | [Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/chen-chen)\|[Code](https://github.com/Xxxxsir/Lethe) |
| USENIX Security<br><sup>2026</sup> | Patcher: Post-Hoc Patching of Backdoored Large Language Models <br> <sup><sub>*Anjun Gao, Yueyang Quan, Yufei Xia, Zhuqing Liu, Minghong Fang*</sub></sup> | Post-hoc patching of a deployed backdoored LLM from a single reported failure case plus the model weights | [Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/gao-anjun) |
| USENIX Security<br><sup>2026</sup> | Unveiling the Pitfalls of Data-Free Backdoor Detection Against Pre-Trained Models <br> <sup><sub>*Quan Zhao, Linkang Du, Yuntao Wang, Zhou Su, Zheng Li, Xiangshan Gao, Yang Zhang*</sub></sup> | Large-scale study (30k+ models) showing data-free backdoor detectors fail on pre-trained models; proposes convergence speed as a new detection side channel | [Paper](https://www.usenix.org/conference/usenixsecurity26/presentation/zhao-quan) |
| ACL Findings<sup>†</sup><br><sup>2026</sup> | SLIP: Soft Label Mechanism and Key-Extraction-Guided CoT-based Defense Against Instruction Backdoor in APIs <br> <sup><sub>*Zhengxian Wu, Juan Wen, Wanli Peng, Haowei Chang, Yinghan Zhou, Yiming Xue*</sub></sup> | Defends instruction backdoors in API settings | [Paper](https://arxiv.org/abs/2508.06153) |
| ACL Findings<br><sup>2026</sup> | P2P: A Poison-to-Poison Remedy for Reliable Backdoor Defense in LLMs <br> <sup><sub>*Shuai Zhao, Xinyi Wu, Shiqian Zhao, Xiaobao Wu, Zhongliang Guo, Yanhao Jia, et al.*</sub></sup> | Poison-to-poison remedy: proactively implants benign triggers that tie trigger-induced representations to a safe output space, overriding malicious triggers | [Paper](https://aclanthology.org/2026.findings-acl.600/) |
| ACL Findings<br><sup>2026</sup> | SAFER: A Controllable Safeguard for LLMs against Backdoor Attacks <br> <sup><sub>*Zirui Hu, Zheng Zhang, Yingjie Wang, Dacheng Tao*</sub></sup> | Inference-time input filter with explicit, provable control over the false acceptance rate (poisoned inputs let through), needing no backdoor samples | [Paper](https://aclanthology.org/2026.findings-acl.705/) |
| ACL Findings<br><sup>2026</sup> | The Adaptive Interrogator: Detecting Trojan LLMs in Multi-Agent Systems via Evolved Conversational Strategies `CTUS` <br> <sup><sub>*Rana Muhammad Shahroz Khan, Ruichen Zhang, Zhen Tan, Charles Fleming, Tianlong Chen*</sub></sup> | Black-box audit for multi-agent systems: an evolutionary search over conversational strategies exposes Trojan LLM agents | [Paper](https://aclanthology.org/2026.findings-acl.1348/) |
| ACL Findings<br><sup>2026</sup> | Why LoRA Fails to Forget: Regularized Low-Rank Adaptation Against Backdoors in Language Models `RoRA` <br> <sup><sub>*Hoang-Chau Luong, Lingwei Chen*</sub></sup> | Shows LoRA keeps backdoors for spectral reasons and fixes it with regularized low-rank adaptation that strengthens forgetting during clean fine-tuning | [Paper](https://aclanthology.org/2026.findings-acl.1732/) |
| ICML<sup>†</sup><br><sup>2026</sup> | BYORn: Bootstrap Your Own Responses to Defend Large Vision-Language Models Against Backdoor Attacks <br> <sup><sub>*Ivan Sabolić, Marin Oršić, Josip Šarić, Sven Lončarić*</sub></sup> | Backdoor defense for LVLMs | [Paper](https://arxiv.org/abs/2606.02947) |
| ICML<br><sup>2026</sup> | From Parameters to Feature Space: Task Arithmetic for Backdoor Mitigation in Model Merging `LFPM` <br> <sup><sub>*Zhenqian Zhu, Yamin Hu, Yiya Diao, Weixiang Li, Haodong Li, Wenjian Luo*</sub></sup> | Backdoor mitigation for model merging: adds an anti-backdoor task vector optimized in feature space (cross-task linearity) rather than editing parameters directly | [Paper](https://openreview.net/forum?id=pkgFEnVR5z) |
| ICML<br><sup>2026</sup> | Uncovering Hidden Triggers: Backdoor Attribution in Language Models `BkdAttr` <br> <sup><sub>*Miao Yu, Zhenhong Zhou, Moayad Aloqaily, Kun Wang, Biwei Huang, Stephen Wang, et al.*</sub></sup> | Causal attribution of LLM backdoors: a sparse ~3% of attention heads carries the backdoor features, and a backdoor vector built from them can switch the backdoor fully on or off | [Paper](https://openreview.net/forum?id=wG7woGoc1b) |
| ICML<br><sup>2026</sup> | From Poisoned to Aware: Fostering Backdoor Self-Awareness in LLMs <br> <sup><sub>*Guangyu Shen, Siyuan Cheng, Xiangzhe Xu, Yuan Zhou, Hanxi Guo, Zhuo Zhang, et al.*</sub></sup> | Inversion-inspired RL post-training builds "backdoor self-awareness": the poisoned LLM reverse-engineers and states its own trigger, which then drives mitigation and detection | [Paper](https://arxiv.org/abs/2510.05169) |
| ICME<sup>†</sup><br><sup>2026</sup> | FlipGuard: Defending Large Language Models Against Quantization-Conditioned Backdoor Attacks <br> <sup><sub>*Aoying Zheng, Anqi Du, Zizhuang Deng, Yuxuan Chen*</sub></sup> | Defense against quantization-conditioned backdoors | [Paper](https://arxiv.org/abs/2606.28962) |
| KDD-W<br><sup>2026</sup> | Your Agent Can Defend Itself against Backdoor Attacks `ReAgent` <br> <sup><sub>*Li Changjiang, Liang Jiacheng, Cao Bochuan, Chen Jinghui, Wang Ting*</sub></sup> | Checks consistency between the agent's intent and its actual execution | [Paper](https://arxiv.org/abs/2506.08336) |
| EMNLP Findings<br><sup>2026</sup> | Why Are LLM Backdoor Defenses Fragmented? A Feature-Level Explanation with Sparse Autoencoders <br> <sup><sub>*Yizhe Zeng, Chenxu Niu, Wei Zhang, Hao Huang, Yunpeng Li, Handongxu, et al.*</sub></sup> | SAE analysis shows dirty-label backdoors use isolated interaction features while clean-label ones use mixed and weight-modified features, explaining why defenses cover only one paradigm | [Paper](https://aclanthology.org/2026.findings-emnlp.198/) |
| EMNLP Findings<br><sup>2026</sup> | Leveraging Teacher-Forcing Token-Level Anomaly Signals for Heterogeneous Backdoor Filtering in LLMs `TTAF` <br> <sup><sub>*Tianxu Han, Jiangming Wang, Chunyi Zhou, Binbin Zhao, Tianyu Du*</sub></sup> | Filters heterogeneous poisoned samples before fine-tuning using token-level anomaly scores computed under teacher forcing | [Paper](https://aclanthology.org/2026.findings-emnlp.585/)\|[Code](https://github.com/Sam-Han2020/TTAF) |
| EMNLP Findings<br><sup>2026</sup> | AutoBackdoor: Automating Backdoor Attacks via LLM Agents <br> <sup><sub>*Yige Li, Zhe Li, Wei Zhao, Nay Myat Min, Hanxun Huang, Xingjun Ma, et al.*</sub></sup> | Agent-driven backdoor red-teaming: an LLM agent generates triggers, builds and refines poisoned data and fine-tunes backdoored models to stress-test defenses | [Paper](https://arxiv.org/abs/2511.16709)\|[Code](https://github.com/bboylyg/AutoBackdoor) |
| EMNLP Findings<br><sup>2026</sup> | Dummy Backdoor as a Defense: Removing Unknown Backdoors via Shared Internal Mechanisms for Generative LLMs <br> <sup><sub>*Kazuki Iwahana, Masaru Matsubayashi, Takuma Koyama, Toshiki Shibahara, Kenichiro Ominato, Akira Ito*</sub></sup> | Implants a known "dummy" backdoor and then fine-tunes it away; since backdoors with the same objective share activation changes, the unknown backdoor is removed too | [Paper](https://aclanthology.org/2026.findings-emnlp.1692/)\|[Code](https://github.com/kaz-iwahana/dummy_backdoor_defense) |
| EMNLP Findings<br><sup>2026</sup> | Guardrails without Shackles: Mitigating Over-Defense in Inference-Time Detection of Fixed-Target Backdoors for LLMs `RatioGuard` <br> <sup><sub>*Bingxu Han, Fang Wang, Bo Zhang, Xingyou Xia, Jun Zhang, Yunbo Cao, et al.*</sub></sup> | Inference-time detection of fixed-target LLM backdoors: triggered output forms a sustained high-confidence plateau, so a global high-confidence token ratio cuts false alarms on deterministic tasks like math | [Paper](https://aclanthology.org/2026.findings-emnlp.1998/) |
| EMNLP Findings<br><sup>2026</sup> | STAR: Detecting Inference-time Backdoors in LLM Reasoning via Prior-Posterior Amplification <br> <sup><sub>*Seong-Gyu Park, Sohee Park, Jisu Lee, Hyunsik Na, Daeseon Choi*</sub></sup> | Detects reasoning backdoors at inference by comparing input-conditioned token probabilities with prior-only reasoning probabilities | [Paper](https://aclanthology.org/2026.findings-emnlp.2010/) |
| EMNLP Findings<br><sup>2026</sup> | Do Backdoored LLMs Share Internal Trigger Representations? Evidence from Frozen SAE Feature Banks <br> <sup><sub>*Minjeong Choi, Jaesin Ahn, Heechul Jung*</sub></sup> | Uses frozen pretrained SAE feature banks to test whether trigger features found on known attacks transfer to unseen backdoored LLMs | [Paper](https://aclanthology.org/2026.findings-emnlp.2186/) |
| EMNLP Findings<br><sup>2026</sup> | LLM Forensics: Where Do Backdoors Hide? Localizing and Controlling Trigger Mechanisms with Sparse Autoencoders <br> <sup><sub>*Wissam Antoun, Francis Kulumba, Théo Lasnier, Benoît Sagot, Djamé Seddah*</sub></sup> | SAE forensics: features that detect a trigger are not necessarily the ones that control the backdoor behavior | [Paper](https://aclanthology.org/2026.findings-emnlp.2418/) |
| arXiv<br><sup>2026</sup> | The Trigger in the Haystack: Extracting and Reconstructing LLM Backdoor Triggers <br> <sup><sub>*Blake Bullwinkel, Giorgio Severi, Keegan Hines, Amanda Minnich, Ram Shankar Siva Kumar, Yonatan Zunger*</sub></sup> | Scans for sleeper-agent-style backdoors and recovers the trigger | [Paper](https://arxiv.org/abs/2602.03085) |
| arXiv<br><sup>2026</sup> | From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors `ClawTrojan` <br> <sup><sub>*Jiejun Tan, Zhicheng Dou, Xinyu Yang, Yuyang Hu, Yiruo Cheng, Xiaoxi Li, et al.*</sub></sup> | Attacks and defenses for multi-step trojans in local agent harnesses | [Paper](https://arxiv.org/abs/2605.31042)\|[Code](https://github.com/RUC-NLPIR/ClawTrojan) |
| arXiv<br><sup>2026</sup> | Quantization as a Malicious Task: Removing Quantization-Conditioned Backdoors via Task Arithmetic <br> <sup><sub>*Kaihsun Yang, Min-Yan Tsai, Chia-Mu Yu*</sub></sup> | Repairs quantization-conditioned backdoors (quantization as a malicious task) | [Paper](https://arxiv.org/abs/2606.20254) |
| arXiv<br><sup>2026</sup> | QuantGuard: Learnable Rounding for Repairing Quantization-Conditioned Backdoors in LLMs <br> <sup><sub>*Aoying Zheng, Anqi Du, Zizhuang Deng, Yuxuan Chen, Shanqing Guo, Kening Zheng*</sub></sup> | Repairs quantization-conditioned backdoors | [Paper](https://arxiv.org/abs/2606.29239) |
| arXiv<br><sup>2026</sup> | Backdoor Decontamination Dynamics in LLM Agents <br> <sup><sub>*Gabriel Huang, Abhay Puri, Léo Boisvert, Alexandre Drouin, Perouz Taslakian, Spandana Gella, et al.*</sub></sup> | Does planting then unlearning a known backdoor also remove unknown ones? | [Paper](https://arxiv.org/abs/2608.11295) |
| arXiv<br><sup>2026</sup> | Detecting Hidden Behaviors in LLMs via Activation-matched Finetuning <br> <sup><sub>*Robin Haselhorst, Lucie Flek, Florian Mai*</sub></sup> | Unsupervised detection without knowing the trigger or target behaviour | [Paper](https://arxiv.org/abs/2609.00351) |
| arXiv<br><sup>2026</sup> | Purifying Backdoored Large Vision-Language Models by Removing Hijacked Directions <br> <sup><sub>*Bojun Yang, Haochen Zhou, Zhifang Zhang, Haobo Wang, Songze Li, Lei Feng*</sub></sup> | Purifies LVLMs by removing hijacked directions in representation space | [Paper](https://arxiv.org/abs/2610.09941)\|[Code](https://github.com/womeimingzi/OrthoPurify) |
| arXiv<br><sup>2026</sup> | A Backdoor Trigger Is Legible in Fine-Tune Weights <br> <sup><sub>*Snigdha Chandan Khilar*</sub></sup> | Finds trigger tokens from static statistics of fine-tune weights, without running the model | [Paper](https://arxiv.org/abs/2611.19304) |
| arXiv<br><sup>2026</sup> | IDEA: Intent-Dominance Evidence Audit for Inference-Time Backdoor Detection in GUI Agents <br> <sup><sub>*Zhizhuo Kou, Sizai Hou, Jian Yang, Ge Sun, Junyu Luo, Wenkai Zhang, et al.*</sub></sup> | Step-level detection for GUI agents: is the instruction losing dominance to irrelevant screen regions? | [Paper](https://arxiv.org/abs/2611.24102) |
| arXiv<br><sup>2026</sup> | ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors in Large Language Models <br> <sup><sub>*Wonjune Seo, Minkyung Park, Saerom Park*</sub></sup> | Repairs quantization-conditioned backdoors | [Paper](https://arxiv.org/abs/2611.32755) |
| NeurIPS<br><sup>2025</sup> | BackdoorLLM: A Comprehensive Benchmark for Backdoor Attacks and Defenses on Large Language Models <br> <sup><sub>*Yige Li, Hanxun Huang, Yunhan Zhao, Xingjun Ma, Jun Sun*</sub></sup> | Benchmark for LLM backdoor attacks and defenses (D&B) | [Paper](https://arxiv.org/abs/2408.12798)\|[Code](https://github.com/bboylyg/BackdoorLLM) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents `ASB` <br> <sup><sub>*Hanrong Zhang, Jingyuan Huang, Kai Mei, Yifei Yao, Zhenting Wang, Chenlu Zhan, et al.*</sub></sup> | Agent Security Bench: attacks and defenses for LLM agents | [Paper](https://arxiv.org/abs/2410.02644)\|[Code](https://github.com/agiresearch/ASB) |
| arXiv<br><sup>2025</sup> | BackdoorVLM: A Benchmark for Backdoor Attacks and Defenses on Vision-Language Models <br> <sup><sub>*Juncheng Li, Yige Li, Hanxun Huang, Yunhao Chen, Xin Wang, Yixu Wang, et al.*</sub></sup> | Benchmark for VLM backdoor attacks and defenses | [Paper](https://arxiv.org/abs/2511.18921)\|[Code](https://github.com/bin015/BackdoorVLM) |
| arXiv<br><sup>2025</sup> | Cross-LLM Generalization of Behavioral Backdoor Detection in AI Agent Supply Chains <br> <sup><sub>*Arun Chowdary Sanna*</sub></sup> | Whether behaviour-trace backdoor detection generalises across LLMs | [Paper](https://arxiv.org/abs/2511.19874) |
| CVPR<sup>†</sup><br><sup>2024</sup> | Nearest is Not Dearest: Towards Practical Defense against Quantization-conditioned Backdoor Attacks <br> <sup><sub>*Boheng Li, Yishuo Cai, Haowei Li, Feng Xue, Zhifeng Li, Yiming Li*</sub></sup> | Defense against quantization-conditioned backdoors | [Paper](https://arxiv.org/abs/2405.12725)\|[Code](https://github.com/AntigoneRandy/QuantBackdoor_EFRAP) |

</details>

> The three subsections below are organised by model family. Candidates were collected from [Awesome-Backdoor-on-LMMs](https://github.com/Robin-WZQ/Awesome-Backdoor-on-LMMs) and each was re-checked against arXiv or the official proceedings page (text-to-image diffusion backdoors are out of scope here; see that list).

<details>
<summary><h3 id="bd-embodied">🦾 Embodied & VLA Agents</h3></summary>

<h4>Attacks (13)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ACL Findings<br><sup>2026</sup> | ATAAT: Adaptive Threat-Aware Adversarial Tuning Framework against Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Kewei Chen, Yayu Long, Shuai Li, Mingsheng Shang*</sub></sup> | Attack framework that picks a gradient-decoupling strategy per threat model to overcome gradient interference (>80% targeted ASR at 5% poisoning) | [Paper](https://aclanthology.org/2026.findings-acl.1077/)\|[arXiv](https://arxiv.org/abs/2605.08612) |
| CVPR<br><sup>2026</sup> | FlowHijack: A Dynamics-Aware Backdoor Attack on Flow-Matching Vision-Language-Action Models <br> <sup><sub>*Xinyuan An, Tao Luo, Gengyun Peng, Yaobing Wang, Kui Ren, Dongxia Wang*</sub></sup> | Targets the vector-field dynamics of flow-matching VLAs | [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/An_FlowHijack_A_Dynamics-Aware_Backdoor_Attack_on_Flow-Matching_Vision-Language-Action_Models_CVPR_2026_paper.html)\|[arXiv](https://arxiv.org/abs/2604.09651) |
| ACL Findings<br><sup>2026</sup> | SilentDrift: Exploiting Action Chunking for Stealthy Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Bingxin Xu, Yuzhang Shang, Binghui Wang, Emilio Ferrara*</sub></sup> | Exploits action chunking and delta-pose open loops for stealthy black-box VLA backdoors | [Paper](https://aclanthology.org/2026.findings-acl.1725/)\|[arXiv](https://arxiv.org/abs/2601.14323) |
| KI<sup>†</sup><br><sup>2026</sup> | !Imperio, smolVLA: The Implications of Data Poisoning on Open Source Robotics <br> <sup><sub>*Stefan Bühler, Mark Schutera*</sub></sup> | Data poisoning of the open-source smolVLA policy; triggers generalise across placements | [Paper](https://arxiv.org/abs/2607.04146)\|[Code](https://github.com/StefanBuhler/ImperioVLAPoisoning) |
| IROS<sup>†</sup><br><sup>2026</sup> | DropVLA: An Action-Level Backdoor Attack on Vision-Language-Action Models <br> <sup><sub>*Zonghuan Xu, Jiayu Li, Yunhan Zhao, Xiang Zheng, Xingjun Ma, Yu-Gang Jiang*</sub></sup> | Action-level backdoor forcing a reusable primitive (e.g. open_gripper) at attacker-chosen decision points; formerly TabVLA | [Paper](https://arxiv.org/abs/2510.10932)\|[Code](https://github.com/megaknight114/TabVLA) |
| arXiv<br><sup>2026</sup> | Inject Once Survive Later: Backdooring Vision-Language-Action Models to Persist Through Downstream Fine-tuning `INFUSE` <br> <sup><sub>*Jianyi Zhou, Yujie Wei, Ruichen Zhen, Bo Zhao, Xiaobo Xia, Rui Shao, et al.*</sub></sup> | Injects into fine-tune-insensitive modules so the backdoor survives arbitrary user fine-tuning of VLA base models | [Paper](https://arxiv.org/abs/2602.00500)\|[Code](https://jianyi2004.github.io/infuse-vla-backdoor/) |
| arXiv<br><sup>2026</sup> | State Backdoor: Towards Stealthy Real-world Poisoning Attack on Vision-Language-Action Model in State Space <br> <sup><sub>*Ji Guo, Wenbo Jiang, Yansong Lin, Yijing Liu, Ruichen Zhang, Guomin Lu, et al.*</sub></sup> | The robot arm's initial state is the trigger, found by a preference-guided genetic algorithm | [Paper](https://arxiv.org/abs/2601.04266) |
| arXiv<br><sup>2026</sup> | Towards Backdoor-Based Ownership Verification for Vision-Language-Action Models `GuardVLA` <br> <sup><sub>*Ming Sun, Rui Wang, Xingrui Yu, Lihua Jing, Hangyu Du, Zhenglin Wan, et al.*</sub></sup> | Backdoor-based ownership verification (watermarking) for VLAs | [Paper](https://arxiv.org/abs/2605.09005) |
| arXiv<br><sup>2026</sup> | When Backdoors Can Be Switched Off: Suppression-Aware Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Nur Afsa Syeda, Mohamed Elmahallawy*</sub></sup> | Suppression-aware backdoors that can be conditionally switched off, evading STRIP-style detection | [Paper](https://arxiv.org/abs/2611.19774) |
| arXiv<br><sup>2025</sup> | AttackVLA: Benchmarking Adversarial and Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Jiayu Li, Yunhan Zhao, Xiang Zheng, Zonghuan Xu, Yige Li, Xingjun Ma, et al.*</sub></sup> | Unified benchmark of adversarial and backdoor attacks on VLAs, plus BackdoorVLA for long-horizon action sequences | [Paper](https://arxiv.org/abs/2511.12149) |
| arXiv<br><sup>2025</sup> | BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization <br> <sup><sub>*Xueyang Zhou, Guiyao Tie, Guowen Zhang, Hechang Wang, Pan Zhou, Lichao Sun*</sub></sup> | Objective-decoupled optimization exposes backdoor vulnerabilities of VLA models | [Paper](https://arxiv.org/abs/2505.16640)\|[Code](https://github.com/Zxy-MLlab/BadVLA) |
| arXiv<br><sup>2025</sup> | Goal-oriented Backdoor Attack against Vision-Language-Action Models via Physical Objects `GoBA` <br> <sup><sub>*Zirun Zhou, Zhengyang Xiao, Haochuan Xu, Jing Sun, Di Wang, Jingfeng Zhang*</sub></sup> | Physical objects as triggers make the VLA execute predefined goal-oriented actions | [Paper](https://arxiv.org/abs/2510.09269)\|[Code](https://github.com/trustmlyoungscientist/GoBA_attack) |
| arXiv<br><sup>2024</sup> | Robot Collapse: Supply Chain Backdoor Attacks Against VLM-based Robotic Manipulation `TrojanRobot` <br> <sup><sub>*Xianlong Wang, Hewen Pan, Hangtao Zhang, Minghui Li, Shengshan Hu, Ziqi Zhou, et al.*</sub></sup> | Supply-chain backdoor module in modular robotic policies, with an LVLM-as-a-backdoor variant | [Paper](https://arxiv.org/abs/2411.11683)\|[Code](https://github.com/TrojanRobot/TrojanRobot.github.io) |

<h4>Defenses (3)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ICRA<sup>†</sup><br><sup>2026</sup> | When Attention Betrays: Erasing Backdoor Attacks in Robotic Policies by Reconstructing Visual Tokens `Bera` <br> <sup><sub>*Xuetao Li, Pinhan Fu, Wenke Huang, Nengyuan Pan, Songhua Yang, Kaiyan Zhao, et al.*</sub></sup> | Test-time erasure of backdoors in robotic policies by locating and masking anomalous-attention visual tokens | [Paper](https://arxiv.org/abs/2602.03153) |
| arXiv<br><sup>2026</sup> | TMT: Runtime Backdoor Detection for Vision-Language-Action Policies on Unseen Tasks <br> <sup><sub>*Zirun Zhou, Jingfeng Zhang, HaoChuan Xu, Xizhe Zhang, Elliott Wen, Jing Sun, et al.*</sub></sup> | Runtime VLA backdoor detection by modelling token manifolds and latent transitions | [Paper](https://arxiv.org/abs/2610.09462)\|[Code](https://zzr42.github.io/tmt/) |
| arXiv<br><sup>2026</sup> | TrustVLA: Mechanism-Guided Inference-Time Defense Against Vision-Language-Action Backdoors <br> <sup><sub>*Pinhan Fu, Xianda Guo, Xuetao Li, Wenke Huang, Ruilin Wang, Weiheng Zhao, et al.*</sub></sup> | Inference-time defense that removes the compact causal visual footprint shared by VLA backdoors | [Paper](https://arxiv.org/abs/2607.12571) |

</details>

<details>
<summary><h3 id="bd-lvlm">🖼️ Large Vision-Language Models (LVLMs)</h3></summary>

<h4>Attacks (29)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| NeurIPS<br><sup>2026</sup> | Token by Token, Compromised: Backdoor Vulnerabilities in Unified Autoregressive Models `ToBAC` <br> <sup><sub>*Tobias Braun, Jonas Grebe, Hossein Shakibania, Anna Rohrbach, Marcus Rohrbach*</sub></sup> | First backdoor on unified autoregressive (understanding + generation) models, via both data poisoning and model-level poisoning | [Paper](https://openreview.net/forum?id=W9D6qk9VIk)\|[Code](https://github.com/multimodal-ai-lab/ToBAC) |
| ICASSP<br><sup>2026</sup> | BadTail: Exploiting Rationale Tails for Stealthy Multimodal Backdoor Attacks <br> <sup><sub>*Haotian Jin, Yang Li, Haihui Fan, Quancai Liu, Bo Li*</sub></sup> | CoT backdoor that appends a short 'exception rule' sentence to the end of the rationale when a visual trigger appears | [Paper](https://ieeexplore.ieee.org/document/11462625) |
| CVPR Findings<br><sup>2026</sup> | BadVLM: Towards Efficient and Resilient Backdoor Attacks on Large Vision-Language Models <br> <sup><sub>*Dang, Ba Luan, Truong, Vu Tuan, Le, Long Bao*</sub></sup> | Trigger optimization for efficient, resilient backdoors on LVLMs in black-box settings | [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Dang_BadVLM_Towards_Efficient_and_Resilient_Backdoor_Attacks_on_Large_Vision-Language_CVPRF_2026_paper.html) |
| IEEE TDSC<br><sup>2026</sup> | Unveiling Trojan Vulnerability in Multimodal Large Language Models with Chain-of-Thought Reasoning `DarkTurn` <br> <sup><sub>*Xindi Li, Yukang Lin, Zhe Liu, Xiaogang Xu, Qingming Li, Lu Zhou, et al.*</sub></sup> | CoT trojan: a correct reasoning chain is followed by a pivot statement that steers to the attacker's conclusion | [Paper](https://ieeexplore.ieee.org/document/11701518) |
| CIKM<sup>†</sup><br><sup>2026</sup> | Anchoring Bias: A Persistent Fairness Backdoor Attack against MLLMs under Continual Learning `PFBA` <br> <sup><sub>*Yuyang Luo, Kai Shu*</sub></sup> | Persistent fairness backdoor in MLLMs that survives continual learning | [Paper](https://arxiv.org/abs/2608.21577)\|[Code](https://github.com/lyygua/PFBA) |
| IEEE TIFS<sup>†</sup><br><sup>2026</sup> | BadBone: Backdoor Attacks Against Backbone Models in Visual Prompt Learning <br> <sup><sub>*Ziqing Yang, Rui Wen, Xinlei He, Yun Shen, Michael Backes, Yang Zhang*</sub></sup> | Backdoors in backbone models that persist through visual prompt learning and evade six model-level defenses | [Paper](https://arxiv.org/abs/2605.31246)\|[Code](https://github.com/TrustAIRLab/BadBone) |
| ECCV<sup>†</sup><br><sup>2026</sup> | ReShift: Aha-Moment-Driven Reasoning-Level Backdoor Attacks on Vision-Language Models <br> <sup><sub>*Zhihao Dou, Qinjian Zhao, Zhiqiang Gao, Sumon Biswas*</sub></sup> | Reasoning-level backdoor that redirects the chain of thought at an 'aha moment' while staying coherent | [Paper](https://arxiv.org/abs/2607.00361)\|[Code](https://github.com/AlbertZhaoCA/ReShift) |
| ICML<sup>‡</sup><br><sup>2026</sup> | CBV: Clean-label Backdoor Attacks on Vision Language Models via Diffusion Models <br> <sup><sub>*Ji Guo, Xiaolong Qin, Cencen Liu, Jielei Wang, Jierun Chen, Wenbo Jiang*</sub></sup> | Clean-label backdoor on VLMs using diffusion-generated poisoned images with GradCAM-guided masks | [Paper](https://arxiv.org/abs/2605.02202) |
| arXiv<br><sup>2026</sup> | Context-Shielded Backdoor Attack against Large Vision-Language Models `StripWake` <br> <sup><sub>*Zhifang Zhang, Qiang Huang, Chenpeng Wang, Weitong Chen, Olaf Maennel, Wei Emma Zhang, et al.*</sub></sup> | Dormant backdoor that only awakens under visual-token compression at deployment | [Paper](https://arxiv.org/abs/2611.01252) |
| arXiv<br><sup>2026</sup> | Cross-Modal Backdoor Attack on Connector-based Multimodal Large Language Models <br> <sup><sub>*Runhe Wang, Li Bai, Zhaoxia Yin, Haibo Hu, Songze Li*</sub></sup> | Exploits the connector between vision and language modules of MLLMs for cross-modal backdoors | [Paper](https://arxiv.org/abs/2605.07490) |
| arXiv<br><sup>2026</sup> | Follow My Eyes: Backdoor Attacks on Goal-Directed Scanpath Prediction <br> <sup><sub>*Diana Romero, Mutahar Ali, Momin Ahmad Khan, Habiba Farrukh, Fatima Anwar, Salma Elmalaki*</sub></sup> | First backdoor attacks on VLM-based goal-directed scanpath prediction | [Paper](https://arxiv.org/abs/2604.08766) |
| arXiv<br><sup>2026</sup> | FreqDoor: A Hidden Trojan in the Frequency Domain for Backdoor Attacks on Vision-Language Models <br> <sup><sub>*Yasir Arafat Prodhan, Sadad Hasan, Mohammed Imamul Hassan Bhuiyan*</sub></sup> | Frequency-domain triggers for VLM backdoors | [Paper](https://arxiv.org/abs/2609.07048) |
| arXiv<br><sup>2026</sup> | Hidden Ads: Behavior Triggered Semantic Backdoors for Advertisement Injection in Vision Language Models <br> <sup><sub>*Duanyi Yao, Changyue Li, Zhicong Huang, Cheng Hong, Songze Li*</sub></sup> | Recommendation-seeking behaviour triggers unauthorized advertisement injection | [Paper](https://arxiv.org/abs/2603.27522) |
| arXiv<br><sup>2026</sup> | Multimodal Backdoor Attack on VLMs for Autonomous Driving via Graffiti and Cross-Lingual Triggers <br> <sup><sub>*Jiancheng Wang, Lidan Liang, Yong Wang, Zengzhen Su, Haifeng Xia, Yuanting Yan, et al.*</sub></sup> | Graffiti and cross-lingual triggers backdoor driving VLMs without hurting clean metrics | [Paper](https://arxiv.org/abs/2604.04630) |
| CVPR<br><sup>2025</sup> | BadToken: Token-level Backdoor Attacks to Multi-modal Large Language Models <br> <sup><sub>*Zenghui Yuan, Jiawen Shi, Pan Zhou, Neil Zhenqiang Gong, Lichao Sun*</sub></sup> | First token-level backdoor attack on MLLMs | [Paper](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400ae927/299buyfnYBy)\|[arXiv](https://arxiv.org/abs/2503.16023) |
| NAACL<br><sup>2025</sup> | ImgTrojan: Jailbreaking Vision-Language Models with ONE Image <br> <sup><sub>*Xijia Tao, Shuai Zhong, Lei Li, Qi Liu, Lingpeng Kong*</sub></sup> | Jailbreak backdoor planted by poisoning a single image-caption pair | [Paper](https://aclanthology.org/2025.naacl-long.360/)\|[arXiv](https://arxiv.org/abs/2403.02910)\|[Code](https://github.com/xijia-tao/ImgTrojan) |
| CVPR<br><sup>2025</sup> | Revisiting Backdoor Attacks against Large Vision-Language Models from Domain Shift `MABA` <br> <sup><sub>*Siyuan Liang, Jiawei Liang, Tianyu Pang, Chao Du, Aishan Liu, Mingli Zhu, et al.*</sub></sup> | Domain-agnostic triggers placed via multimodal attribution stay effective under visual and text domain shift | [Paper](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400j477/2999SblAZlC)\|[arXiv](https://arxiv.org/abs/2406.18844)\|[Code](https://github.com/LiangSiyuan21/MABA) |
| ACL Findings<br><sup>2025</sup> | Shadow-Activated Backdoor Attacks on Multimodal Large Language Models `BadMLLM` <br> <sup><sub>*Ziyi Yin, Muchao Ye, Yuanpu Cao, Jiaqi Wang, Aofei Chang, Han Liu, et al.*</sub></sup> | Shadow-activated backdoor: malicious content injected only when the response concerns a shadowed object | [Paper](https://aclanthology.org/2025.findings-acl.248/)\|[Code](https://github.com/ericyinyzy/BadMLLM) |
| CVPR<br><sup>2025</sup> | Stealthy Backdoor Attack in Self-Supervised Learning Vision Encoders for Large Vision Language Models `BadVision` <br> <sup><sub>*Zhaoyi Liu, Huan Zhang*</sub></sup> | Backdoored SSL vision encoders induce visual hallucinations in downstream LVLMs | [Paper](https://ieeexplore.ieee.org/document/11092582)\|[arXiv](https://arxiv.org/abs/2502.18290)\|[Code](https://github.com/6zHAOyi/BadVision) |
| IJCV<br><sup>2025</sup> | VL-Trojan: Multimodal Instruction Backdoor Attacks against Autoregressive Visual Language Models <br> <sup><sub>*Jiawei Liang, Siyuan Liang, Man Luo, Aishan Liu, Dongchen Han, Ee-Chien Chang, et al.*</sub></sup> | Multimodal instruction backdoor against autoregressive VLMs | [Paper](https://link.springer.com/article/10.1007/s11263-025-02368-9)\|[arXiv](https://arxiv.org/abs/2402.13851)\|[Code](https://github.com/JWLiang007/VL-Trojan) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Backdooring Vision-Language Models with Out-Of-Distribution Data `VLOOD` <br> <sup><sub>*Weimin Lyu, Jiachen Yao, Saumya Gupta, Lu Pang, Tao Sun, Lingjie Yi, et al.*</sub></sup> | Backdoors VLMs in image-to-text tasks using only out-of-distribution data | [Paper](https://arxiv.org/abs/2410.01264) |
| arXiv<br><sup>2025</sup> | Backdoor Attack on Vision Language Models with Stealthy Semantic Manipulation `BadSem` <br> <sup><sub>*Zhiyuan Zhong, Zhen Sun, Yepang Liu, Xinlei He, Guanhong Tao*</sub></sup> | Deliberately misaligned image-text pairs act as implicit semantic triggers | [Paper](https://arxiv.org/abs/2506.07214) |
| arXiv<br><sup>2025</sup> | Concept-Guided Backdoor Attack on Vision Language Models <br> <sup><sub>*Haoyu Shen, Weimin Lyu, Haotian Xu, Tengfei Ma*</sub></sup> | Concept-level triggers operate on semantics rather than raw pixels | [Paper](https://arxiv.org/abs/2512.00713) |
| arXiv<br><sup>2025</sup> | Natural Reflection Backdoor Attack on Vision Language Model for Autonomous Driving <br> <sup><sub>*Ming Liu, Siyuan Liang, Koushik Howlader, Liwen Wang, Dacheng Tao, Wensheng Zhang*</sub></sup> | Natural reflections as triggers make driving VLMs produce long, delayed responses | [Paper](https://arxiv.org/abs/2505.06413) |
| arXiv<br><sup>2025</sup> | TokenSwap: Backdoor Attack on the Compositional Understanding of Large Vision-Language Models <br> <sup><sub>*Zhifang Zhang, Qiqi Tao, Jiaqi Lv, Na Zhao, Lei Feng, Joey Tianyi Zhou*</sub></sup> | Targets compositional understanding by swapping tokens, evading detection of fixed-pattern targets | [Paper](https://arxiv.org/abs/2509.24566) |
| ICML-W<br><sup>2024</sup> | Physical Backdoor Attack can Jeopardize Driving with Vision-Large-Language Models `BadVLMDriver` <br> <sup><sub>*Zhenyang Ni, Rui Ye, Yuxi Wei, Zhen Xiang, Yanfeng Wang, Siheng Chen*</sub></sup> | Physical-object backdoor against driving VLMs, built with an automated instruction-based pipeline | [Paper](https://icml.cc/virtual/2024/38112)\|[arXiv](https://arxiv.org/abs/2404.12916) |
| ECCV<br><sup>2024</sup> | TrojVLM: Backdoor Attack Against Vision Language Models <br> <sup><sub>*Weimin Lyu, Lu Pang, Tengfei Ma, Haibin Ling, Chao Chen*</sub></sup> | Backdoor on VLM image-to-text generation that inserts target text while preserving original semantics | [Paper](https://link.springer.com/chapter/10.1007/978-3-031-73650-6_27)\|[arXiv](https://arxiv.org/abs/2409.19232) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Shadowcast: Stealthy Data Poisoning Attacks Against Vision-Language Models <br> <sup><sub>*Yuancheng Xu, Jiarui Yao, Manli Shu, Yanchao Sun, Zichu Wu, Ning Yu, et al.*</sub></sup> | Stealthy poisoning with images visually indistinguishable from benign ones; as few as 50 samples | [Paper](https://arxiv.org/abs/2402.06659)\|[Code](https://vlm-poison.github.io/) |
| arXiv<br><sup>2024</sup> | Test-Time Backdoor Attacks on Multimodal Large Language Models `AnyDoor` <br> <sup><sub>*Dong Lu, Tianyu Pang, Chao Du, Qian Liu, Xianjun Yang, Min Lin*</sub></sup> | Test-time backdoor: adversarial test images inject the backdoor without touching training data | [Paper](https://arxiv.org/abs/2402.08577)\|[Code](https://github.com/sail-sg/AnyDoor) |

<h4>Defenses (14)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| AAAI<br><sup>2026</sup> | Probing Semantic Insensitivity for Inference-Time Backdoor Defense in Multimodal Large Language Model `ToT` <br> <sup><sub>*Xuankun Rong, Wenke Huang, Wenzheng Jiang, Yiming Li, Wenxuan Wang, Mang Ye*</sub></sup> | Trap on Text: perturbs the text prompt and checks semantic consistency and confidence drift to detect triggered inputs | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/40891) |
| AAAI<br><sup>2026</sup> | PurMM: Attention-Guided Test-Time Backdoor Purification in Multimodal Large Language Models <br> <sup><sub>*Wenzheng Jiang, Ke Liang, Xuankun Rong, Jingxuan Zhou, Zhengyi Zhong, Guancheng Wan, et al.*</sub></sup> | Test-time purification that zeroes out visual tokens with anomalous (hijacked) attention | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/40867) |
| ACM MM<sup>†</sup><br><sup>2026</sup> | Beyond Static Cues: Unified Dynamic Detection of MLLM Backdoors via Dual-Flow Trajectory Analysis `EVO-Detect` <br> <sup><sub>*Yinzhen Huang, Jiahe Xie, Yitong Sun, Ruochen Zhang, Xingxing Wei*</sub></sup> | Dynamic detection of MLLM backdoors by monitoring internal signals in early decoding steps | [Paper](https://arxiv.org/abs/2610.20319) |
| ICML<sup>†</sup><br><sup>2026</sup> | From Internal Diagnosis to External Auditing: A VLM-Driven Paradigm for Data-Free Online Backdoor Defense <br> <sup><sub>*Binyan Xu, Fan Yang, Xilin Dai, Di Tang, Kehuan Zhang*</sub></sup> | External semantic auditing with independent VLMs as gatekeepers for test-time backdoor defense | [Paper](https://arxiv.org/abs/2601.19448) |
| AAAI<sup>†</sup><br><sup>2026</sup> | SRD: Reinforcement-Learned Semantic Perturbation for Backdoor Defense in VLMs <br> <sup><sub>*Shuhan Xu, Siyuan Liang, Hongling Zheng, Aishan Liu, Xinbiao Wang, Yong Luo, et al.*</sub></sup> | RL-learned semantic perturbations remove backdoor behaviour in VLMs without trigger knowledge | [Paper](https://arxiv.org/abs/2506.04743)\|[Code](https://github.com/Ciconey/SRD) |
| ICML<sup>†</sup><br><sup>2026</sup> | TCAP: Tri-Component Attention Profiling for Unsupervised Backdoor Detection in MLLM Fine-Tuning <br> <sup><sub>*Mingzu Liu, Hao Fang, Runmin Cong*</sub></sup> | Unsupervised filtering of backdoor samples via tri-component attention profiling | [Paper](https://arxiv.org/abs/2601.21692)\|[Code](https://github.com/m1ng2u/TCAP) |
| arXiv<br><sup>2026</sup> | A Patch-based Cross-view Regularized Framework for Backdoor Defense in Multimodal Large Language Models <br> <sup><sub>*Tianmeng Fang, Yong Wang, Zetai Kong, Zengzhen Su, Jun Wang, Chengjin Yu, et al.*</sub></sup> | Patch augmentation and cross-view regularization constrain backdoor behaviour in MLLMs | [Paper](https://arxiv.org/abs/2604.04488) |
| arXiv<br><sup>2026</sup> | Detecting Chain-of-Thought Hijacking in Backdoored Multimodal Large Reasoning Models `InertiaGuard` <br> <sup><sub>*Zhifang Zhang, Qi Wei, Weitong Chen, Olaf Maennel, Wei Emma Zhang, zuomin ren, et al.*</sub></sup> | Training-free detector of CoT hijacks: honest reasoning revises at high-entropy moments, hijacks turn near-deterministically | [Paper](https://arxiv.org/abs/2610.16598) |
| arXiv<br><sup>2026</sup> | Not All Tokens Are Equal: Region-Aware Consistency Repair of Backdoors in MLLMs `RACER` <br> <sup><sub>*Jiali Wei, Ming Fan, Mingkun Zhang, Haoyu Wang, Jun Sun, Guoheng Sun, et al.*</sub></sup> | Model-level repair using region-aware consistency of layer-to-layer token evolution | [Paper](https://arxiv.org/abs/2608.24354) |
| arXiv<br><sup>2026</sup> | Selective Channel Restoration for Backdoored Vision-Language Models `PSR` <br> <sup><sub>*Shuming Liu, Zhifang Zhang, Suqin Yuan, Khin Mi Mi Aung, Zhuoyi Lin, Lei Feng*</sub></sup> | Perturb-Select-Restore: sparse updates to the projector exploit 'projection fragility' of backdoored VLMs | [Paper](https://arxiv.org/abs/2609.37759) |
| arXiv<br><sup>2026</sup> | Self-Purification Mitigates Backdoors in Multimodal Diffusion Language Models `DiSP` <br> <sup><sub>*Guangnian Wan, Qi Li, Gongfan Fang, Xinyin Ma, Xinchao Wang*</sub></sup> | Self-purification defense for backdoors in multimodal diffusion language models | [Paper](https://arxiv.org/abs/2602.22246) |
| arXiv<br><sup>2026</sup> | Test-Time Attention Purification for Backdoored Large Vision Language Models `CleanSight` <br> <sup><sub>*Zhifang Zhang, Bojun Yang, Shuo He, Weitong Chen, Wei Emma Zhang, Olaf Maennel, et al.*</sub></sup> | Training-free, test-time attention purification for backdoored LVLMs | [Paper](https://arxiv.org/abs/2603.12989) |
| NeurIPS<sup>‡</sup><br><sup>2025</sup> | Backdoor Cleaning without External Guidance in MLLM Fine-tuning `BYE` <br> <sup><sub>*Xuankun Rong, Wenke Huang, Jian Liang, Jinhe Bi, Xun Xiao, Yiming Li, et al.*</sub></sup> | Filters backdoor samples during MLLM fine-tuning using attention-entropy patterns, with no external guidance | [Paper](https://arxiv.org/abs/2505.16916)\|[Code](https://github.com/XuankunRong/BYE) |
| arXiv<br><sup>2025</sup> | Robust Anti-Backdoor Instruction Tuning in LVLMs <br> <sup><sub>*Yuan Xun, Siyuan Liang, Xiaojun Jia, Xinwei Liu, Xiaochun Cao*</sub></sup> | Robust instruction tuning that only fine-tunes adapters and text embeddings to resist backdoors | [Paper](https://arxiv.org/abs/2506.05401) |

</details>

<details>
<summary><h3 id="bd-clip">🧲 Vision-Language Pre-training (CLIP & SSL Encoders)</h3></summary>

<h4>Attacks (19)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| IEEE TCSVT<br><sup>2026</sup> | BadPromptFL: Parameters-Free Backdoor Attack on Vision-Language Federated Learning <br> <sup><sub>*Maozhen Zhang, Mengnan Zhao, Wei Wang, Bo Wang*</sub></sup> | Backdoor attack on prompt-based federated learning of vision-language models, without touching model parameters | [Paper](https://ieeexplore.ieee.org/document/11569791/)\|[arXiv](https://arxiv.org/abs/2508.08040) |
| AAAI<br><sup>2026</sup> | Dormant Backdoor: Weaponizing Model Finetuning for Feasible Backdoor Attacks Against Pretrained Models <br> <sup><sub>*Ruitao Li, Jiakai Wang, Hairong Chen, Huihu Ding, Jinghan Zhou, Renshuai Tao*</sub></sup> | Process-as-trigger: a dormant backdoor is amplified by the victim's own downstream fine-tuning (bilevel optimization over the fine-tuning trajectory) | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/39480)\|[Code](https://github.com/Blury233/FinetuningBackdoor/) |
| IEEE IoT-J<br><sup>2026</sup> | Stealthy Backdoor Carriers: The Threat of Visual Prompts to CLIP `SBC` <br> <sup><sub>*Maozhen Zhang, Mengnan Zhao, Wei Wang, Bo Wang*</sub></sup> | Stealthy backdoor carriers: visual prompts covertly and persistently inject backdoors into CLIP | [Paper](https://ieeexplore.ieee.org/abstract/document/11328089)\|[Code](https://github.com/Maozhen-Zhang/sbc) |
| arXiv<br><sup>2026</sup> | Adjustable Text-Guided Backdoor Attacks with Natural-Word Triggers on Multimodal Pretrained Models `TGB` <br> <sup><sub>*Yiyang Zhang, Chaojian Yu, Ziming Hong, Yuanjie Shao, Qinmu Peng, Tongliang Liu, et al.*</sub></sup> | Natural-word triggers with adjustable attack strength via visual adversarial perturbations | [Paper](https://arxiv.org/abs/2604.05809)\|[Code](https://github.com/feng07zyy/TGB) |
| arXiv<br><sup>2026</sup> | Backdoor Attacks on Multi-modal Contrastive Learning <br> <sup><sub>*Simi D Kuniyilh, Rita Machacy*</sub></sup> | Survey of backdoor attacks on multimodal contrastive learning | [Paper](https://arxiv.org/abs/2601.11006) |
| arXiv<br><sup>2026</sup> | BadCLIP++: Stealthy and Persistent Backdoors in Multimodal Contrastive Learning <br> <sup><sub>*Siyuan Liang, Yongcheng Jing, Yingjie Wang, Jiaxing Huang, Ee-chien Chang, Dacheng Tao*</sub></sup> | Semantic-fusion QR micro-triggers give stealthy and persistent backdoors in multimodal contrastive learning | [Paper](https://arxiv.org/abs/2602.17168) |
| CVPR<br><sup>2025</sup> | Invisible Backdoor Attack against Self-supervised Learning <br> <sup><sub>*Hanrong Zhang, Zhenting Wang, Boheng Li, Fulin Lin, Tingxu Han, Mingyu Jin, et al.*</sub></sup> | Imperceptible triggers optimized to be disentangled from SSL augmentations | [Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_Invisible_Backdoor_Attack_against_Self-supervised_Learning_CVPR_2025_paper.pdf)\|[arXiv](https://arxiv.org/abs/2405.14672)\|[Code](https://github.com/Zhang-Henry/INACTIVE) |
| ICML<br><sup>2025</sup> | MP-Nav: Enhancing Data Poisoning Attacks against Multimodal Learning <br> <sup><sub>*Jingfeng Zhang, Prashanth Krishnamurthy, Naman Patel, Anthony Tzes, Farshad Khorrami*</sub></sup> | Selects concept pairs and robust instances to make multimodal data poisoning far more effective | [Paper](https://icml.cc/virtual/2025/poster/43444) |
| IEEE TMM<br><sup>2025</sup> | Rapid Switchable Backdoor Attack on Any CLIP Model With Multiple Target Classes `MRTNet` <br> <sup><sub>*Bing Wang, Kun Cao, Dizhan Xue, Shengsheng Qian, Changsheng Xu*</sub></sup> | Multi-target backdoor on any CLIP model with rapid target switching, no retraining of the victim | [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11552011) |
| NeurIPS<sup>†</sup><br><sup>2025</sup> | ToxicTextCLIP: Text-Based Poisoning and Backdoor Attacks on CLIP Pre-training <br> <sup><sub>*Xin Yao, Haiyang Zhao, Yimin Chen, Jiawei Guo, Kecheng Huang, Ming Zhao*</sub></sup> | Generates high-quality adversarial texts to poison and backdoor CLIP from the text side during pre-training | [Paper](https://arxiv.org/abs/2511.00446)\|[Code](https://github.com/xinyaocse/ToxicTextCLIP/) |
| arXiv<br><sup>2025</sup> | Backdooring CLIP through Concept Confusion `CCA` <br> <sup><sub>*Lijie Hu, Junchi Liao, Weimin Lyu, Shaopeng Fu, Tianhao Huang, Shu Yang, et al.*</sub></sup> | Concept-confusion attack: human-understandable concepts act as internal triggers, with no explicit input modification | [Paper](https://arxiv.org/abs/2503.09095) |
| MICCAI<br><sup>2024</sup> | BAPLe: Backdoor Attacks on Medical Foundational Models using Prompt Learning <br> <sup><sub>*Asif Hanif, Fahad Shamshad, Muhammad Awais, Muzammal Naseer, Fahad Shahbaz Khan, Karthik Nandakumar, et al.*</sub></sup> | Plants a backdoor in medical foundation models through learnable prompts during prompt learning | [Paper](https://papers.miccai.org/miccai-2024/094-Paper3117.html)\|[arXiv](https://arxiv.org/abs/2408.07440)\|[Code](https://github.com/asif-hanif/baple) |
| CVPR<br><sup>2024</sup> | BadCLIP: Dual-Embedding Guided Backdoor Attack on Multimodal Contrastive Learning <br> <sup><sub>*Siyuan Liang, Mingli Zhu, Aishan Liu, Baoyuan Wu, Xiaochun Cao, Ee-Chien Chang*</sub></sup> | Dual-embedding guided trigger optimization for stealthy backdoors in multimodal contrastive learning | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Liang_BadCLIP_Dual-Embedding_Guided_Backdoor_Attack_on_Multimodal_Contrastive_Learning_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2311.12075)\|[Code](https://github.com/LiangSiyuan21/BadCLIP) |
| CVPR<br><sup>2024</sup> | BadCLIP: Trigger-Aware Prompt Learning for Backdoor Attacks on CLIP <br> <sup><sub>*Jiawang Bai, Kuofeng Gao, Shaobo Min, Shu-Tao Xia, Zhifeng Li, Wei Liu*</sub></sup> | Trigger-aware prompt learning affects both image and text encoders to backdoor CLIP downstream | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Bai_BadCLIP_Trigger-Aware_Prompt_Learning_for_Backdoor_Attacks_on_CLIP_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2311.16194)\|[Code](https://github.com/jiawangbai/BadCLIP) |
| IEEE S&P<br><sup>2024</sup> | Distribution Preserving Backdoor Attack in Self-supervised Learning <br> <sup><sub>*Guanhong Tao, Zhenting Wang, Shiwei Feng, Guangyu Shen, Shiqing Ma, Xiangyu Zhang*</sub></sup> | Distribution-preserving poisoning: moves poisoned samples back in-distribution to evade SSL backdoor defenses | [Paper](https://ieeexplore.ieee.org/abstract/document/10646825) |
| Comput. Secur.<br><sup>2024</sup> | GhostEncoder: Stealthy Backdoor Attacks with Dynamic Triggers to Pre-trained Encoders in Self-supervised Learning <br> <sup><sub>*Qiannan Wang, Changchun Yin, Zhe Liu, Liming Fang, Run Wang, Chenhao Lin*</sub></sup> | Dynamic, invisible triggers for backdooring self-supervised encoders | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0167404824001561)\|[arXiv](https://arxiv.org/abs/2310.00626) |
| ICML<br><sup>2023</sup> | Data Poisoning Attacks Against Multimodal Encoders <br> <sup><sub>*Ziqing Yang, Xinlei He, Zheng Li, Michael Backes, Mathias Humbert, Pascal Berrang, et al.*</sub></sup> | Three poisoning attacks on multimodal encoders (image/text side), plus pre- and post-training defenses | [Paper](https://proceedings.mlr.press/v202/yang23f.html)\|[arXiv](https://arxiv.org/abs/2209.15266)\|[Code](https://github.com/zqypku/mm_poison/) |
| IEEE S&P<br><sup>2022</sup> | BadEncoder: Backdoor Attacks to Pre-trained Encoders in Self-Supervised Learning <br> <sup><sub>*Jinyuan Jia, Yupei Liu, Neil Zhenqiang Gong*</sub></sup> | First backdoor on self-supervised encoders: optimizes a backdoored image encoder so every downstream classifier inherits it | [Paper](https://ieeexplore.ieee.org/document/9833644)\|[arXiv](https://arxiv.org/abs/2108.00352)\|[Code](https://github.com/jinyuan-jia/BadEncoder) |
| arXiv<br><sup>2021</sup> | Poisoning and Backdooring Contrastive Learning <br> <sup><sub>*Nicholas Carlini, Andreas Terzis*</sub></sup> | Poisoning a tiny fraction of web-scale image-text pairs is enough to plant backdoors in contrastive (CLIP-style) pre-training | [Paper](https://arxiv.org/abs/2106.09667) |

<h4>Defenses (28)</h4>

| **Pub.** | **Title** | **Key Idea** | **Links** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| AAAI<br><sup>2026</sup> | DIFT: Protecting Contrastive Learning Against Data Poisoning Backdoor Attacks <br> <sup><sub>*Jiang Zhu, Yulin Jin, Qingqing Ye, Zhibiao Guo, Kun Fang, Ruochen Du, et al.*</sub></sup> | Training-time defense: density-based identification of poisoned samples early in contrastive learning, then fine-tuning to remove the backdoor | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/37141) |
| NDSS<br><sup>2026</sup> | InverTune: A Backdoor Defense Method for Multimodal Contrastive Learning via Backdoor-Adversarial Correlation Analysis <br> <sup><sub>*Mengyuan Sun, Yu Li, Yuchen Liu, Bo Du, Yunjie Ge*</sub></sup> | Backdoor removal for multimodal contrastive models via trigger inversion and fine-tuning, with minimal assumptions | [Paper](https://www.ndss-symposium.org/wp-content/uploads/2026-f1666-paper.pdf)\|[arXiv](https://arxiv.org/abs/2506.12411) |
| PAKDD<br><sup>2026</sup> | Region-Level Black-Box Defense Against Stealthy Embedding-Space Backdoors in CLIP `CLIPGuard` <br> <sup><sub>*Ahmed Abdelnaby, Mohamed Elmahallawy*</sub></sup> | Lightweight black-box, region-level defense against embedding-space backdoors in CLIP | [Paper](https://link.springer.com/chapter/10.1007/978-981-92-1947-6_20)\|[arXiv](https://arxiv.org/abs/2609.31558)\|[Code](https://github.com/wsu-cyber-security-lab-ai/CLIPGuard) |
| MTAP<br><sup>2026</sup> | Robust Defense Strategies for Multimodal Contrastive Learning: Efficient Fine-tuning Against Backdoor Attacks <br> <sup><sub>*Md. Iqbal Hossain, Afia Sajeeda, Neeresh Kumar Perla, Ming Shao*</sub></sup> | Rectifies poisoned CLIP by contrasting it with an oracle to locate triggers and affected labels | [Paper](https://link.springer.com/article/10.1007/s11042-026-21339-x)\|[arXiv](https://arxiv.org/abs/2511.13545) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | CLIP-Inspector: Model-Level Backdoor Detection for Prompt-Tuned CLIP via OOD Trigger Inversion <br> <sup><sub>*Akshit Jindal, Saket Anand, Chetan Arora, Vikram Goyal*</sub></sup> | Model-level check of whether a prompt-tuned CLIP is backdoored, reconstructing the trigger | [Paper](https://arxiv.org/abs/2604.09101) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | DetectViT: Test-time Backdoor Detection for Vision Transformers via Inter-Head Attention Discrepancy <br> <sup><sub>*Siquan Huang, Yijiang Li, Xingfu Yan, Ningzhi Gao, Leyu Shi, Ying Gao*</sub></sup> | Test-time ViT backdoor detection from attention-hijacking patterns, needing no data or outputs | [Paper](https://arxiv.org/abs/2611.23770)\|[Code](https://github.com/siquanhuang/DetectViT) |
| NeurIPS<br><sup>2026</sup> | The Platonic Defense: Backdoor Defense for Self-Supervised Encoders in the Era of Large Scale Pre-training <br> <sup><sub>*Tuo Chen, Minjing Dong, Benlei Cui, Jie Gui, Jian Liu*</sub></sup> | Attack-, model- and modality-agnostic black-box test-time defense for self-supervised encoders based on the Platonic representation hypothesis | [Paper](https://openreview.net/forum?id=AprP1QZ0Te) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | Perturb and Recover: Fine-tuning for Effective Backdoor Removal from CLIP `PAR` <br> <sup><sub>*Naman Deep Singh, Francesco Croce, Matthias Hein*</sub></sup> | Perturb and Recover: simple fine-tuning that removes backdoors from CLIP while preserving accuracy | [Paper](https://arxiv.org/abs/2412.00727)\|[Code](https://github.com/nmndeep/PerturbAndRecover) |
| arXiv<br><sup>2026</sup> | BAPLe++: Cross-Model Transferability and Prompt-Level Defense of Backdoors in Medical Foundation Models <br> <sup><sub>*Ufaq Khan, Umair Nawaz, Satyajit Tourani, Awais Rauf, Fahad Shamshad, Asif Hanif, et al.*</sub></sup> | Cross-model transfer of prompt-based backdoors, plus DePLe prompt-level defense | [Paper](https://arxiv.org/abs/2611.10764)\|[Code](https://github.com/Ufaqkhan/Baple-Plus-Plus) |
| arXiv<br><sup>2026</sup> | BackdoorIDS: Zero-shot Backdoor Detection for Pretrained Vision Encoder <br> <sup><sub>*Siquan Huang, Yijiang Li, Ningzhi Gao, Xingfu Yan, Leyu Shi, Ying Gao*</sub></sup> | Zero-shot, inference-time backdoor sample detection for pretrained vision encoders | [Paper](https://arxiv.org/abs/2603.11664) |
| arXiv<br><sup>2026</sup> | Beyond Native Success: Auditing Deployment-Interface Exposure of CLIP Backdoors `DIFE` <br> <sup><sub>*Kunlan Xiang, Haomiao Yang, Wenbo Jiang*</sub></sup> | Audits backdoored CLIP checkpoints across deployment interfaces | [Paper](https://arxiv.org/abs/2606.17815) |
| arXiv<br><sup>2026</sup> | GARD: Gradient-Guided Adversarial Representation Defense against Backdoors in Multimodal Contrastive Learning Models <br> <sup><sub>*Yuhong Wang, Yujun Cai, Lei Feng, Songze Li*</sub></sup> | Target- and trigger-agnostic post-hoc defense guided by gradients | [Paper](https://arxiv.org/abs/2611.14143) |
| arXiv<br><sup>2026</sup> | When Modalities Fail to Tango: Conformal Backdoor Detection in Multimodal Contrastive Learning <br> <sup><sub>*Yiming Chen, Kemou Li, Haiwei Wu, Jiantao Zhou*</sub></sup> | Conformal prediction gives provable confidence bounds for detecting poisoned image-text pairs | [Paper](https://arxiv.org/abs/2608.04052) |
| ICML<br><sup>2025</sup> | A Closer Look at Backdoor Attacks on CLIP <br> <sup><sub>*Shuo He, Zhifang Zhang, Feng Liu, Roy Lee, Bo An, Lei Feng*</sub></sup> | Empirical study of how backdoor images are represented inside CLIP | [Paper](https://icml.cc/virtual/2025/poster/46006) |
| CVPR<br><sup>2025</sup> | DeDe: Detecting Backdoor Samples for SSL Encoders via Decoders <br> <sup><sub>*Sizai Hou, Songze Li, Duanyi Yao*</sub></sup> | Detects triggered inputs on SSL encoders by spotting activated backdoor mappings via decoding | [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Hou_DeDe_Detecting_Backdoor_Samples_for_SSL_Encoders_via_Decoders_CVPR_2025_paper.html)\|[arXiv](https://arxiv.org/abs/2411.16154)\|[Code](https://github.com/tardisblue9/DeDe) |
| ICLR<br><sup>2025</sup> | Detecting Backdoor Samples in Contrastive Language Image Pretraining <br> <sup><sub>*Hanxun Huang, Sarah Erfani, Yige Li, Xingjun Ma, James Bailey*</sub></sup> | Detects backdoor samples in web-scale CLIP data (e.g. cleans CC3M in ~15 minutes) | [Paper](https://iclr.cc/virtual/2025/poster/30032)\|[arXiv](https://arxiv.org/abs/2502.01385)\|[Code](https://github.com/HanxunH/Detect-CLIP-Backdoor-Samples) |
| TMLR<sup>†</sup><br><sup>2025</sup> | Effective Backdoor Mitigation in Vision-Language Models Depends on the Pre-training Objective <br> <sup><sub>*Sahil Verma, Gantavya Bhatt, Avi Schwarzschild, Soumye Singhal, Arnav Mohanty Das, Chirag Shah, et al.*</sub></sup> | Shows CleanCLIP's effectiveness depends heavily on the pre-training objective | [Paper](https://arxiv.org/abs/2311.14948) |
| arXiv<br><sup>2025</sup> | Assimilation Matters: Model-level Backdoor Detection in Vision-Language Pretrained Models `AMDET` <br> <sup><sub>*Zhongqi Wang, Jie Zhang, Shiguang Shan, Xilin Chen*</sub></sup> | Model-level backdoor detection for CLIP without prior knowledge; finds natural backdoor features in OpenAI CLIP | [Paper](https://arxiv.org/abs/2512.00343)\|[Code](https://github.com/Robin-WZQ/AMDET) |
| arXiv<br><sup>2025</sup> | Neural Antidote: Class-Wise Prompt Tuning for Purifying Backdoors in CLIP `CBPT` <br> <sup><sub>*Jiawei Kong, Hao Fang, Sihang Guo, Chenxi Qing, Kuofeng Gao, Bin Chen, et al.*</sub></sup> | Class-wise backdoor prompt tuning purifies poisoned CLIP through text prompts only | [Paper](https://arxiv.org/abs/2502.19269) |
| CVPR<br><sup>2024</sup> | Semantic Shield: Defending Vision-Language Models Against Backdooring and Poisoning via Fine-grained Knowledge Alignment <br> <sup><sub>*Alvi Md Ishmam, Christopher Thomas*</sub></sup> | Defends contrastively trained VLMs against backdoors and poisoning | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Ishmam_Semantic_Shield_Defending_Vision-Language_Models_Against_Backdooring_and_Poisoning_via_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2411.15673)\|[Code](https://github.com/IshmamAlvi/Semantic-Shield) |
| ICML<sup>‡</sup><br><sup>2024</sup> | Better Safe than Sorry: Pre-training CLIP against Targeted Data Poisoning and Backdoor Attacks `SafeCLIP` <br> <sup><sub>*Wenhan Yang, Jingdong Gao, Baharan Mirzasoleiman*</sub></sup> | Safely pre-trains CLIP against targeted data poisoning and backdoor attacks | [Paper](https://arxiv.org/abs/2310.05862)\|[Code](https://github.com/BigML-CS-UCLA/SafeCLIP) |
| arXiv<br><sup>2024</sup> | Adversarial Backdoor Defense in CLIP `ABD` <br> <sup><sub>*Junhao Kuang, Siyuan Liang, Jiawei Liang, Kuanrong Liu, Xiaochun Cao*</sub></sup> | Adversarial backdoor defense: data augmentation aligning features with crafted adversarial examples | [Paper](https://arxiv.org/abs/2409.15968) |
| arXiv<br><sup>2024</sup> | CleanerCLIP: Fine-grained Counterfactual Semantic Augmentation for Backdoor Defense in Contrastive Learning <br> <sup><sub>*Yuan Xun, Siyuan Liang, Xiaojun Jia, Xinwei Liu, Xiaochun Cao*</sub></sup> | Fine-grained counterfactual semantic augmentation strengthens CLIP backdoor removal | [Paper](https://arxiv.org/abs/2409.17601) |
| arXiv<br><sup>2024</sup> | Defending Multimodal Backdoored Models by Repulsive Visual Prompt Tuning `RVPT` <br> <sup><sub>*Zhifang Zhang, Shuo He, Haobo Wang, Bingquan Shen, Lei Feng*</sub></sup> | Repulsive visual prompt tuning with a feature-repelling loss defends backdoored CLIP | [Paper](https://arxiv.org/abs/2412.20392) |
| USENIX Security<br><sup>2023</sup> | ASSET: Robust Backdoor Data Detection Across a Multiplicity of Deep Learning Paradigms <br> <sup><sub>*Minzhou Pan, Yi Zeng, Lingjuan Lyu, Xue Lin, Ruoxi Jia*</sub></sup> | Actively induces different behaviours on backdoor vs clean samples to detect poisoned data across learning paradigms | [Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/pan)\|[arXiv](https://arxiv.org/abs/2302.11408)\|[Code](https://github.com/ruoxi-jia-group/ASSET) |
| ICCV<br><sup>2023</sup> | CleanCLIP: Mitigating Data Poisoning Attacks in Multimodal Contrastive Learning <br> <sup><sub>*Hritik Bansal, Nishad Singhi, Yu Yang, Fan Yin, Aditya Grover, Kai-Wei Chang*</sub></sup> | Fine-tuning with unimodal self-supervised objectives breaks spurious trigger-target associations in CLIP | [Paper](https://openaccess.thecvf.com/content/ICCV2023/html/Bansal_CleanCLIP_Mitigating_Data_Poisoning_Attacks_in_Multimodal_Contrastive_Learning_ICCV_2023_paper.html)\|[arXiv](https://arxiv.org/abs/2303.03323)\|[Code](https://github.com/nishadsinghi/CleanCLIP) |
| CVPR<br><sup>2023</sup> | Detecting Backdoors in Pre-trained Encoders `DECREE` <br> <sup><sub>*Shiwei Feng, Guanhong Tao, Siyuan Cheng, Guangyu Shen, Xiangzhe Xu, Yingqi Liu, et al.*</sub></sup> | First backdoor detection for pre-trained encoders, needing neither classifier heads nor labels | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Feng_Detecting_Backdoors_in_Pre-Trained_Encoders_CVPR_2023_paper.html)\|[arXiv](https://arxiv.org/abs/2303.15180)\|[Code](https://github.com/GiantSeaweed/DECREE) |
| NeurIPS<br><sup>2023</sup> | Robust Contrastive Language-Image Pre-training against Data Poisoning and Backdoor Attacks `RoCLIP` <br> <sup><sub>*Wenhan Yang, Jingdong Gao, Baharan Mirzasoleiman*</sub></sup> | Robust CLIP pre-training against targeted poisoning and backdoors | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/2232e8fee69b150005ac420bfa83d705-Abstract-Conference.html)\|[arXiv](https://arxiv.org/abs/2303.06854) |

</details>


--------------------------------------------------------------------------------------


<details open>
<summary><h2 id="benchmarks">📊 Benchmarks & Datasets</h2></summary>

**🧠 Mind map** · representative works by sub-direction (full list in the tables below)

```mermaid
mindmap
  root((Benchmarks & Datasets))
    Web
      MiniWoB++ · WebShop
      Mind2Web · Mind2Web 2
      WebArena · VisualWebArena
      WebVoyager · Online-Mind2Web
      WebArena-Pro · TimeWarp
      ShopGym · Persona2Web
    Mobile
      AITW · AndroidControl
      AndroidWorld · AndroidLab
      SPA-Bench · A3
      GUI Odyssey · AMEX
      iOSWorld · AndroidDaily
      MemGUI-Bench · GUI-CEval
    Desktop & OS
      OSWorld · OSWorld 2.0
      WindowsAgentArena · WindowsWorld
      macOSWorld · MacAgentBench
      TheAgentCompany · SaaS-Bench
      Spider2-V · ScienceBoard
      OSWorld-Science · CADWorld
    Cross-platform
      VisualAgentBench · CRAB
      AgentStudio · GUI-World
      OS-Omni · GUITAR
      ComponentBench · CUA-Recovery
    Grounding & Understanding
      ScreenSpot-Pro · UI-Vision
      MMBench-GUI · AutoGUI-v2
      ScreenHaystack · IGG
      GUI-Primitives · WinDeskGround
      Screen2Words · Widget Captioning
```

<h4 id="bench-web">- Web</h4>

| **Name** | **Pub.** | **Title** | **Links** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[WebArena-Pro](https://github.com/McGill-NLP/webarena-pro)** | NeurIPS<br><sup>2026</sup> | WebArena-Pro: A Heterogeneous, Multimodal, Reproducible Benchmark for Web Agents <br> <sup><sub>*Imene Kerboua, Fatemeh Pesaran Zadeh, Xing Han Lù, Weijian Qi, Alexander Miller, Junyi Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2611.17955)\|[Code](https://github.com/McGill-NLP/webarena-pro) |
| **ShopGym** | NeurIPS<br><sup>2026</sup> | ShopGym: An Integrated Framework for Realistic Simulation and Scalable Benchmarking of E-Commerce Web Agents <br> <sup><sub>*Chinmay Savadikar, Mingyu Zhao, Yuanzheng Zhu, Han Li, Shuang Xie, Alberto Castelo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.16116)\|Code |
| **[TimeWarp](https://github.com/sparklabutah/timewarp)** | NeurIPS<br><sup>2026</sup> | TimeWarp: Evaluating Web Agents by Revisiting the Past <br> <sup><sub>*Md Farhan Ishmam, Kenneth Marino*</sub></sup> | [Paper](https://arxiv.org/abs/2603.04949)\|[Code](https://github.com/sparklabutah/timewarp) |
| **BreakingWeb** | NeurIPS<br><sup>2026</sup> | Constructing Challenging Browser-Use Tasks by Controlled Environment Interventions <br> <sup><sub>*Xunjian Yin, Tianchen Guan, Jinao Wang, Weili Cao, Daisy Lin, Royce Cheng-Yue, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.35814)\|[Project](https://breakingweb.app) |
| **Ledger** | NeurIPS<br><sup>2026</sup> | Ledger: A Path-Validated, Database-Grounded Benchmark for Enterprise Web Agents <br> <sup><sub>*Xiao Yang, Mo Sha, Yiran Li, Chengjin Tian, Sheng Wang, Fangyuan Zhou, et al.*</sub></sup> | [Paper](https://openreview.net/forum?id=LUGEM2rYcv)\|Code |
| **Persona2Web** | ICML<br><sup>2026</sup> | Persona2Web: Benchmarking Personalized Web Agents for Contextual Reasoning with User History <br> <sup><sub>*Serin Kim, Sangam Lee, Dongha Lee*</sub></sup> | [Paper](https://arxiv.org/abs/2602.17003)\|[Project](https://serin-kimm.github.io/Persona2Web/) |
| **[Ego2Web](https://github.com/Yui010206/Ego2Web)** | CVPR<br><sup>2026</sup> | Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos <br> <sup><sub>*Shoubin Yu, Lei Shu, Antoine Yang, Yao Fu, Srinivas Sunkara, Maria Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.22529)\|[Code](https://github.com/Yui010206/Ego2Web) |
| **WebRetriever** | ECCV<br><sup>2026</sup> | WebRetriever: A Large-Scale Comprehensive Benchmark for Efficient Web Agent Evaluation <br> <sup><sub>*Wei Dong, Tianyu Fu, Zhe Yu, Hanning Wang, Anyang Su, Zhizhou Fang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2607.06118)\|[Project](https://mininglamp-ai.github.io/WebRetriever) |
| **Amazon-Bench** | ACL<br><sup>2026</sup> | A Functionality-Grounded Benchmark for Evaluating Web Agents in E-commerce Domains <br> <sup><sub>*Xianren Zhang, Shreyas Prasad, Di Wang, Qiuhai Zeng, Suhang Wang, Wenbo Yan, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.68/)\|Code |
| **MirrorCAPTCHA** | ACL<br><sup>2026</sup> | MirrorCAPTCHA: Wild CAPTCHA, Wild Distribution, Wild Web-based Platform Meet Multimodal LLM Agents <br> <sup><sub>*Xiangyu Wu, Yuwei Hu, Tianyu Cui, Yueying Tian, Qing-Guo Chen, Zhao Xu, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.1431/)\|Code |
| **SkillShift-Bench** | EMNLP<br><sup>2026</sup> | SkillShift-Bench: Benchmarking Skill Learning under Environment Evolution for Web Agents <br> <sup><sub>*Bo-Yu Chen, Zhi Zhou, Yu-Feng Li*</sub></sup> | [Paper](https://arxiv.org/abs/2610.33528)\|[Project](https://skillshift-bench.github.io/) |
| **MisVisAgentBench** | EMNLP<br><sup>2026</sup> | When Charts Deceive Web Agents: A Paired Benchmark for Misleading Visualization-Grounded Tasks <br> <sup><sub>*Yisheng Li, Dongming Han, Hongkun Pan, Bingcheng Mao, Zijian Wang, Yunlong Mao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.12823)\|Code |
| **CAP** | COLM<br><sup>2026</sup> | CAP: A Scalable Benchmark for Evaluating Cross-Site Browser Agents with Complex Actions and Perception <br> <sup><sub>*Zejun Xu, Taiyi Chen, Jin Li, Yongtong Gu, Qi Cheng, Aixuan Lv, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2608.08392)\|[Project](https://warriorxu0302.github.io/CAP-Bench/) |
| **WebStep** | COLM<br><sup>2026</sup> | Where Did It Go Wrong? Process-Level Evaluation of Web Agents with Semantic State Tracking <br> <sup><sub>*Jiwan Chung, JiHyuk Byun, Vibhav Vineet, Seon Joo Kim*</sub></sup> | [Paper](https://arxiv.org/abs/2606.15673)\|[Project](https://jiwanchung.github.io/webstep) |
| **WebMall** | SIGIR<br><sup>2026</sup> | WebMall -- A Multi-Shop Benchmark for Evaluating Web Agents <br> <sup><sub>*Ralph Peeters, Aaron Steiner, Luca Schwarz, Julian Yuya Caspary, Christian Bizer*</sub></sup> | [Paper](https://arxiv.org/abs/2508.13024)\|Code |
| **VAF** | ACL Findings<br><sup>2026</sup> | How do Visual Attributes Influence Web Agents? A Comprehensive Evaluation of User Interface Design Factors <br> <sup><sub>*Kuai Yu, Naicheng Yu, Han Wang, Rui Yang, Huan Zhang*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.1723/)\|Code |
| **KNOWS** | EMNLP Findings<br><sup>2026</sup> | The Hard Part Comes After Search: Benchmarking Web Agents on Synthesizing, Organizing, and Displaying Knowledge <br> <sup><sub>*Alexander Gill, Md Farhan Ishmam, Xuyen Nguyen, Neha Bhat, Parker Henry DeYoung, Fateme Hashemi Chaleshtori, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.2127/)\|Code |
| **Odysseys** | arXiv<br><sup>2026</sup> | Odysseys: Benchmarking Web Agents on Realistic Long Horizon Tasks <br> <sup><sub>*Lawrence Keunho Jang, Jing Yu Koh, Daniel Fried, Ruslan Salakhutdinov*</sub></sup> | [Paper](https://arxiv.org/abs/2604.24964)\|Code |
| **[WebForge](https://github.com/yuandaxia2001/WebForge)** | arXiv<br><sup>2026</sup> | WebForge: Breaking the Realism-Reproducibility-Scalability Trilemma in Browser Agent Benchmark <br> <sup><sub>*Peng Yuan, Yuyang Yin, Yuxuan Cai, Zheng Wei*</sub></sup> | [Paper](https://arxiv.org/abs/2604.10988)\|[Code](https://github.com/yuandaxia2001/WebForge) |
| **[Mind2Web 2](https://github.com/OSU-NLP-Group/Mind2Web-2)** | NeurIPS<br><sup>2025</sup> | Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge <br> <sup><sub>*Boyu Gou, Zanming Huang, Yuting Ning, Yu Gu, Michael Lin, Weijian Qi, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.21506)\|[Code](https://github.com/OSU-NLP-Group/Mind2Web-2) |
| **[MMInA](https://github.com/shulin16/MMInA)** | ACL<br><sup>2025</sup> | MMInA: Benchmarking Multihop Multimodal Internet Agents <br> <sup><sub>*Shulin Tian, Ziniu Zhang, Liangyu Chen, Ziwei Liu*</sub></sup> | [Paper](https://arxiv.org/abs/2404.09992)\|[Code](https://github.com/shulin16/MMInA) |
| **[Online-Mind2Web](https://github.com/OSU-NLP-Group/Online-Mind2Web)** | COLM<br><sup>2025</sup> | An Illusion of Progress? Assessing the Current State of Web Agents <br> <sup><sub>*Tianci Xue, Weijian Qi, Tianneng Shi, Chan Hee Song, Boyu Gou, Dawn Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2504.01382)\|[Code](https://github.com/OSU-NLP-Group/Online-Mind2Web) |
| **[BrowserGym](https://github.com/ServiceNow/BrowserGym)** | TMLR<br><sup>2025</sup> | The BrowserGym Ecosystem for Web Agent Research <br> <sup><sub>*Thibault Le Sellier De Chezelles, Maxime Gasse, Alexandre Drouin, Massimo Caccia, Léo Boisvert, Megh Thakkar, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.05467)\|[Code](https://github.com/ServiceNow/BrowserGym) |
| **[WebChoreArena](https://github.com/WebChoreArena/WebChoreArena)** | arXiv<br><sup>2025</sup> | WebChoreArena: Evaluating Web Browsing Agents on Realistic Tedious Web Tasks <br> <sup><sub>*Atsuyuki Miyai, Zaiying Zhao, Kazuki Egashira, Atsuki Sato, Tatsumi Sunada, Shota Onohara, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2506.01952)\|[Code](https://github.com/WebChoreArena/WebChoreArena) |
| **[WorkArena](https://github.com/ServiceNow/WorkArena)** | ICML<br><sup>2024</sup> | WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks? <br> <sup><sub>*Alexandre Drouin, Maxime Gasse, Massimo Caccia, Issam H. Laradji, Manuel Del Verme, Tom Marty, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2403.07718)\|[Code](https://github.com/ServiceNow/WorkArena) |
| **[WebLINX](https://github.com/McGill-NLP/weblinx)** | ICML<br><sup>2024</sup> | WebLINX: Real-World Website Navigation with Multi-Turn Dialogue <br> <sup><sub>*Xing Han Lù, Zdeněk Kasner, Siva Reddy*</sub></sup> | [Paper](https://arxiv.org/abs/2402.05930)\|[Code](https://github.com/McGill-NLP/weblinx) |
| **[WebArena](https://github.com/web-arena-x/webarena)** | ICLR<br><sup>2024</sup> | WebArena: A Realistic Web Environment for Building Autonomous Agents <br> <sup><sub>*Shuyan Zhou, Frank F. Xu, Hao Zhu, Xuhui Zhou, Robert Lo, Abishek Sridhar, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2307.13854)\|[Code](https://github.com/web-arena-x/webarena) |
| **[WebVoyager](https://github.com/MinorJerry/WebVoyager)** | ACL<br><sup>2024</sup> | WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models <br> <sup><sub>*Hongliang He, Wenlin Yao, Kaixin Ma, Wenhao Yu, Yong Dai, Hongming Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2401.13919)\|[Code](https://github.com/MinorJerry/WebVoyager) |
| **[VisualWebArena](https://github.com/web-arena-x/visualwebarena)** | ACL<br><sup>2024</sup> | VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks <br> <sup><sub>*Jing Yu Koh, Robert Lo, Lawrence Jang, Vikram Duvvur, Ming Chong Lim, Po-Yu Huang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2401.13649)\|[Code](https://github.com/web-arena-x/visualwebarena) |
| **AssistantBench** | EMNLP<br><sup>2024</sup> | AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks? <br> <sup><sub>*Ori Yoran, Samuel Joseph Amouyal, Chaitanya Malaviya, Ben Bogin, Ofir Press, Jonathan Berant*</sub></sup> | [Paper](https://arxiv.org/abs/2407.15711)\|Code |
| **[WebCanvas](https://github.com/iMeanAI/WebCanvas)** | arXiv<br><sup>2024</sup> | WebCanvas: Benchmarking Web Agents in Online Environments <br> <sup><sub>*Yichen Pan, Dehan Kong, Sida Zhou, Cheng Cui, Yifei Leng, Bing Jiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.12373)\|[Code](https://github.com/iMeanAI/WebCanvas) |
| **[Mind2Web](https://github.com/OSU-NLP-Group/Mind2Web)** | NeurIPS<br><sup>2023</sup> | Mind2Web: Towards a Generalist Agent for the Web <br> <sup><sub>*Xiang Deng, Yu Gu, Boyuan Zheng, Shijie Chen, Samuel Stevens, Boshi Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2306.06070)\|[Code](https://github.com/OSU-NLP-Group/Mind2Web) |
| **[WebShop](https://github.com/princeton-nlp/WebShop)** | NeurIPS<br><sup>2022</sup> | WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents <br> <sup><sub>*Shunyu Yao, Howard Chen, John Yang, Karthik Narasimhan*</sub></sup> | [Paper](https://arxiv.org/abs/2207.01206)\|[Code](https://github.com/princeton-nlp/WebShop) |
| **[MiniWoB++](https://github.com/Farama-Foundation/miniwob-plusplus)** | ICLR<br><sup>2018</sup> | Reinforcement Learning on Web Interfaces Using Workflow-Guided Exploration <br> <sup><sub>*Evan Zheran Liu, Kelvin Guu, Panupong Pasupat, Tianlin Shi, Percy Liang*</sub></sup> | [Paper](https://arxiv.org/abs/1802.08802)\|[Code](https://github.com/Farama-Foundation/miniwob-plusplus) |


<h4 id="bench-mobile">- Mobile</h4>

| **Name** | **Pub.** | **Title** | **Links** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[FingerTip 20K](https://github.com/tsinghua-fib-lab/FingerTip-20K)** | ICLR<br><sup>2026</sup> | FingerTip 20K: A Benchmark for Proactive and Personalized Mobile LLM Agents <br> <sup><sub>*Qinglong Yang, Haoming Li, Haotian Zhao, Xiaokai Yan, Jingtao Ding, Fengli Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.21071)\|[Code](https://github.com/tsinghua-fib-lab/FingerTip-20K) |
| **GUI-CEval** | CVPR<br><sup>2026</sup> | GUI-CEval: A Hierarchical and Comprehensive Chinese Benchmark for Mobile GUI Agents <br> <sup><sub>*Yang Li, Yuchen Liu, Haoyu Lu, Zhiqiang Xia, Hongzhen Wang, Kaiyang Han, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.15039)\|Code |
| **[A3](https://github.com/YuxiangChai/A3)** | ACL<br><sup>2026</sup> | A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation <br> <sup><sub>*Yuxiang Chai, Shunye Tang, Han Xiao, Weifeng Lin, Hanhao Li, Jiayu Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2501.01149)\|[Code](https://github.com/YuxiangChai/A3) |
| **MobileWorld** | ACL<br><sup>2026</sup> | MobileWorld: Benchmarking Autonomous Mobile Agents in Agent-User Interactive and MCP-Augmented Environments <br> <sup><sub>*Quyu Kong, Xu Zhang, Zhenyu Yang, Nolan Gao, Chen Liu, Panrong Tong, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2512.19432)\|Code |
| **MAS-Bench** | ACL<br><sup>2026</sup> | MAS-Bench: A Unified Benchmark for Shortcut-Augmented Hybrid Mobile GUI Agents <br> <sup><sub>*Pengxiang Zhao, Guangyi Liu, Yaozhen Liang, Weiqing He, Zhengxi Lu, WenHao Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2509.06477)\|Code |
| **DAC-Bench** | ACL<br><sup>2026</sup> | DAC-Bench: A Decision-Aware Benchmark for Compositional Mobile GUI Tasks <br> <sup><sub>*Yuqing Zhang, Honghui Sheng, Xueyu Hu, Shengyu Zhang, Fei Wu*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.2064/)\|Code |
| **[MobileGym](https://github.com/Purewhiter/mobilegym)** | EMNLP<br><sup>2026</sup> | MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research <br> <sup><sub>*Dingbang Wu, Rui Hao, Haiyang Wang, Shuzhe Wu, Han Xiao, Zhenghong Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.26114)\|[Code](https://github.com/Purewhiter/mobilegym) |
| **MID-Bench** | EMNLP<br><sup>2026</sup> | Why Act Without Asking? Evaluating Mobile GUI Agents under Ambiguous Instructions <br> <sup><sub>*Yeongjae Cho, Jungwuk Park, Tae-Min Choi, Chiyoun Park, Mincheol Kim, Kookhoi Kim*</sub></sup> | [Paper](https://aclanthology.org/2026.emnlp-main.1236/)\|Code |
| **[AppSim-Bench](https://github.com/Acrab-Agentic-Labs/AppSim)** | EMNLP<br><sup>2026</sup> | APPSim-Bench: Bridging Real-world Apps and Reproducible Evaluation for Mobile GUI Agents <br> <sup><sub>*Jintian Feng, Long Chen, Xiao Yu, Jiayi Dai, Chenglong Liu, Haoru Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.07712)\|[Code](https://github.com/Acrab-Agentic-Labs/AppSim) |
| **D-GARA** | AAAI<br><sup>2026</sup> | D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies <br> <sup><sub>*Sen Chen, Tong Zhao, Yi Bin, Fei Ma, Wenqi Shao, Zheng Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2511.16590)\|Code |
| **ProBench** | AAAI<br><sup>2026</sup> | ProBench: Benchmarking GUI Agents with Accurate Process Information <br> <sup><sub>*Leyang Yang, Ziwei Wang, Xiaoxuan Tang, Sheng Zhou, Dajun Chen, Wei Jiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2511.09157)\|Code |
| **[MemGUI-Bench](https://github.com/lgy0404/MemGUI-Bench)** | ACM MM<br><sup>2026</sup> | MemGUI-Bench: Benchmarking Memory of Mobile GUI Agents in Dynamic Environments <br> <sup><sub>*Guangyi Liu, Pengxiang Zhao, Yaozhen Liang, Qinyi Luo, Shunye Tang, Yuxiang Chai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2602.06075)\|[Code](https://github.com/lgy0404/MemGUI-Bench) |
| **AnyAppBench** | EMNLP Findings<br><sup>2026</sup> | Same Tasks, Different Apps: Why Mobile GUI Agents Fail to Generalize? <br> <sup><sub>*Tien Tran, Nam Ho Koh, Daiki E. Matsunaga, Ayush Jain, Kee-Eung Kim*</sub></sup> | [Paper](https://arxiv.org/abs/2609.34139)\|[Project](https://anyappbench.github.io) |
| **AndroidReality** | arXiv<br><sup>2026</sup> | AndroidReality: How Far Are Mobile Agents from the Real World? <br> <sup><sub>*Xiaoou Liu, Longchao Da, Hanyang Chen, Yuan Ling, Hua Wei*</sub></sup> | [Paper](https://arxiv.org/abs/2608.07775)\|Code |
| **iOSWorld** | arXiv<br><sup>2026</sup> | iOSWorld: A Benchmark for Personally Intelligent Phone Agents <br> <sup><sub>*Lawrence Keunho Jang, Mareks Woodside, Geronimo Carom, Andrew Keunwoo Jang, Jing Yu Koh, Ruslan Salakhutdinov*</sub></sup> | [Paper](https://arxiv.org/abs/2606.09764)\|Code |
| **AndroidDaily** | arXiv<br><sup>2026</sup> | AndroidDaily: A Verifiable Benchmark for Mobile GUI Agents on Real-World Closed-Source Applications <br> <sup><sub>*Yifan Sui, Xin Huang, Hongbing Li, Fang Xu, Jiahe Lv, Haolong Yan, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.27761)\|Code |
| **[KnowU-Bench](https://github.com/ZJU-REAL/KnowU-Bench)** | arXiv<br><sup>2026</sup> | KnowU-Bench: Towards Interactive, Proactive, and Personalized Mobile Agent Evaluation <br> <sup><sub>*Tongbo Chen, Zhengxi Lu, Zhan Xu, Guocheng Shao, Shaohan Zhao, Fei Tang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.08455)\|[Code](https://github.com/ZJU-REAL/KnowU-Bench) |
| **[VenusBench-Mobile](https://github.com/inclusionAI/UI-Venus/tree/VenusBench-Mobile)** | arXiv<br><sup>2026</sup> | VenusBench-Mobile: A Challenging and User-Centric Benchmark for Mobile GUI Agents with Capability Diagnostics <br> <sup><sub>*Yichen Gong, Zhuohan Cai, Sunhao Dai, Yuqi Zhou, Zhangxuan Gu, Changhua Meng, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.06182)\|[Code](https://github.com/inclusionAI/UI-Venus/tree/VenusBench-Mobile) |
| **MobileBench-OL** | arXiv<br><sup>2026</sup> | MobileBench-OL: A Comprehensive Chinese Benchmark for Evaluating Mobile GUI Agents in Real-World Environment <br> <sup><sub>*Qinzhuo Wu, Zhizhuo Yang, Hanhao Li, Pengzhi Gao, Wei Liu, Jian Luan*</sub></sup> | [Paper](https://arxiv.org/abs/2601.20335)\|Code |
| **[SPA-Bench](https://github.com/ai-agents-2030/SPA-Bench)** | ICLR<br><sup>2025</sup> | SPA-Bench: A Comprehensive Benchmark for SmartPhone Agent Evaluation <br> <sup><sub>*Jingxuan Chen, Derek Yuen, Bin Xie, Yuhao Yang, Gongwei Chen, Zhihao Wu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.15164)\|[Code](https://github.com/ai-agents-2030/SPA-Bench) |
| **[AndroidWorld](https://github.com/google-research/android_world)** | ICLR<br><sup>2025</sup> | AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents <br> <sup><sub>*Christopher Rawles, Sarah Clinckemaillie, Yifan Chang, Jonathan Waltz, Gabrielle Lau, Marybeth Fair, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2405.14573)\|[Code](https://github.com/google-research/android_world) |
| **[GUI Odyssey](https://github.com/OpenGVLab/GUI-Odyssey)** | ICCV<br><sup>2025</sup> | GUIOdyssey: A Comprehensive Dataset for Cross-App GUI Navigation on Mobile Devices <br> <sup><sub>*Quanfeng Lu, Wenqi Shao, Zitao Liu, Lingxiao Du, Fanqing Meng, Boxuan Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.08451)\|[Code](https://github.com/OpenGVLab/GUI-Odyssey) |
| **[AndroidLab](https://github.com/THUDM/Android-Lab)** | ACL<br><sup>2025</sup> | AndroidLab: Training and Systematic Benchmarking of Android Autonomous Agents <br> <sup><sub>*Yifan Xu, Xiao Liu, Xueqiao Sun, Siyi Cheng, Hao Yu, Hanyu Lai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2410.24024)\|[Code](https://github.com/THUDM/Android-Lab) |
| **AMEX** | ACL Findings<br><sup>2025</sup> | AMEX: Android Multi-annotation Expo Dataset for Mobile GUI Agents <br> <sup><sub>*Yuxiang Chai, Siyuan Huang, Yazhe Niu, Han Xiao, Liang Liu, Dingyu Zhang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2407.17490)\|Code |
| **[AndroidControl](https://github.com/google-research/google-research/tree/master/android_control)** | NeurIPS<br><sup>2024</sup> | On the Effects of Data Scale on UI Control Agents <br> <sup><sub>*Wei Li, William Bishop, Alice Li, Chris Rawles, Folawiyo Campbell-Ajala, Divya Tyamagundlu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.03679)\|[Code](https://github.com/google-research/google-research/tree/master/android_control) |
| **[AITZ](https://github.com/IMNearth/CoAT)** | EMNLP Findings<br><sup>2024</sup> | Android in the Zoo: Chain-of-Action-Thought for GUI Agents <br> <sup><sub>*Jiwen Zhang, Jihao Wu, Yihua Teng, Minghui Liao, Nuo Xu, Xiao Xiao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2403.02713)\|[Code](https://github.com/IMNearth/CoAT) |
| **[AndroidArena](https://github.com/AndroidArenaAgent/AndroidArena)** | KDD<br><sup>2024</sup> | Understanding the Weakness of Large Language Model Agents within a Complex Android Environment <br> <sup><sub>*Mingzhe Xing, Rongkai Zhang, Hui Xue, Qi Chen, Fan Yang, Zhen Xiao*</sub></sup> | [Paper](https://arxiv.org/abs/2402.06596)\|[Code](https://github.com/AndroidArenaAgent/AndroidArena) |
| **[LlamaTouch](https://github.com/LlamaTouch/LlamaTouch)** | UIST<br><sup>2024</sup> | LlamaTouch: A Faithful and Scalable Testbed for Mobile UI Task Automation <br> <sup><sub>*Li Zhang, Shihe Wang, Xianqing Jia, Zhihan Zheng, Yunhe Yan, Longxi Gao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2404.16054)\|[Code](https://github.com/LlamaTouch/LlamaTouch) |
| **MobileAgentBench** | arXiv<br><sup>2024</sup> | MobileAgentBench: An Efficient and User-Friendly Benchmark for Mobile LLM Agents <br> <sup><sub>*Luyuan Wang, Yongyu Deng, Yiwei Zha, Guodong Mao, Qinmin Wang, Tianchen Min, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.08184)\|[Project](https://MobileAgentBench.github.io) |
| **[B-MoCA](https://github.com/jylee425/b-moca)** | arXiv<br><sup>2024</sup> | Benchmarking Mobile Device Control Agents across Diverse Configurations <br> <sup><sub>*Juyong Lee, Taywon Min, Minyong An, Dongyoon Hahm, Haeone Lee, Changyeon Kim, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2404.16660)\|[Code](https://github.com/jylee425/b-moca) |
| **[AITW](https://github.com/google-research/google-research/tree/master/android_in_the_wild)** | NeurIPS<br><sup>2023</sup> | Android in the Wild: A Large-Scale Dataset for Android Device Control <br> <sup><sub>*Christopher Rawles, Alice Li, Daniel Rodriguez, Oriana Riva, Timothy Lillicrap*</sub></sup> | [Paper](https://arxiv.org/abs/2307.10088)\|[Code](https://github.com/google-research/google-research/tree/master/android_in_the_wild) |
| **[Mobile-Env](https://github.com/X-LANCE/Mobile-Env)** | arXiv<br><sup>2023</sup> | Mobile-Env: Building Qualified Evaluation Benchmarks for LLM-GUI Interaction <br> <sup><sub>*Danyang Zhang, Zhennan Shen, Rui Xie, Situo Zhang, Tianbao Xie, Zihan Zhao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2305.08144)\|[Code](https://github.com/X-LANCE/Mobile-Env) |
| **[PixelHelp](https://github.com/google-research/google-research/tree/master/seq2act)** | ACL<br><sup>2020</sup> | Mapping Natural Language Instructions to Mobile UI Action Sequences <br> <sup><sub>*Yang Li, Jiacong He, Xin Zhou, Yuan Zhang, Jason Baldridge*</sub></sup> | [Paper](https://arxiv.org/abs/2005.03776)\|[Code](https://github.com/google-research/google-research/tree/master/seq2act) |


<h4 id="bench-desktop">- Desktop / OS</h4>

| **Name** | **Pub.** | **Title** | **Links** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **PPT-Eval** | ICML<br><sup>2026</sup> | PPT-Eval: A Benchmark for Computer-Use Agents on PowerPoint Tasks <br> <sup><sub>*Apurva Gandhi, Vishwas Suryanarayanan, Raja Hasnain Anwar, Firoz Shaik, Shubhang Desai, Thong Q. Nguyen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.31154)\|[Project](https://microsoft.github.io/ppteval) |
| **PSBench** | ICML<br><sup>2026</sup> | PSBench: Editing Image via GUI Agents in Photoshop <br> <sup><sub>*Yinuo Zhang, Zian Cheng, Ziya Zhao, Zongyu Li, Bingshuo Liu, Qingbin Liu, et al.*</sub></sup> | [Paper](https://openreview.net/forum?id=O93cZGxYB1)\|Code |
| **[ScienceBoard](https://github.com/OS-Copilot/ScienceBoard)** | ICLR<br><sup>2026</sup> | ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows <br> <sup><sub>*Qiushi Sun, Zhoumianze Liu, Chang Ma, Zichen Ding, Fangzhi Xu, Zhangyue Yin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2505.19897)\|[Code](https://github.com/OS-Copilot/ScienceBoard) |
| **DeskCraft** | EMNLP<br><sup>2026</sup> | DeskCraft: Benchmarking Desktop Agents on Professional Workflows and Human-in-the-Loop Collaboration <br> <sup><sub>*Wenkai Wang, Tao Xiong, Jingchen Ni, Yunpeng Bao, Xiyun Li, Tianqi Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.03103)\|Code |
| **[GUI-360°](https://github.com/2020-qqtcg/GUI-360)** | EMNLP<br><sup>2026</sup> | GUI-360° : A Comprehensive Dataset and Benchmark for Desktop Productivity Computer-Using Agents <br> <sup><sub>*Jian Mu, Chaoyun Zhang, Chiming Ni, Lu Wang, Bo Qiao, Kartik Mathur, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2511.04307)\|[Code](https://github.com/2020-qqtcg/GUI-360) |
| **OLLA** | EMNLP<br><sup>2026</sup> | Are We There Yet? Assessing Computer-Use Agents for Blind Users’ Accessible Interaction with Desktop Applications <br> <sup><sub>*Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi, Jiawei Zhou, I. Ramakrishnan, Vikas Ashok*</sub></sup> | [Paper](https://arxiv.org/abs/2609.00524)\|Code |
| **OS-Marathon** | EMNLP<br><sup>2026</sup> | OS-Marathon: Benchmarking Computer-Use Agents on Vast-Horizon, Repetitive Tasks <br> <sup><sub>*Jing Wu, Wenjie Ai, Daphne Barretto, Yiye Chen, Qingyu Chen, Yuhang He, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.20650)\|Code |
| **[MedCUA-Bench](https://github.com/Jia7878/MedCUA-BenchMark)** | EMNLP Findings<br><sup>2026</sup> | MedCUA-Bench: A Screenshot-Only Benchmark for Clinical Computer-Use Agents <br> <sup><sub>*Jia Yu, Zilong Wang, Xinyang Jiang, Dongsheng Li, Shuo Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2606.03203)\|[Code](https://github.com/Jia7878/MedCUA-BenchMark) |
| **[OSWorld-Science](https://github.com/DiscoAILab/OSWorld-Science)** | arXiv<br><sup>2026</sup> | OSWorld-Science: A Benchmark of Computer Use Agents for Learning and Using Scientific Software <br> <sup><sub>*Dingyuan Dai, Heli Qi, Lei Liu, Yinxi Li, Baiding Chen, Zijun Dou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.39903)\|[Code](https://github.com/DiscoAILab/OSWorld-Science) |
| **OSWorld-Pro** | arXiv<br><sup>2026</sup> | OSWorld-Pro: Process-based Evaluation for Computer Use Agents <br> <sup><sub>*Zhilin Wang, Shaokun Zhang, Yifan Zhang, Hao Zhang, Jin Xu, Binfeng Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.24890)\|Code |
| **CADWorld** | arXiv<br><sup>2026</sup> | CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design <br> <sup><sub>*Zihan Dong, Yuanzhe Liu, Zhiyuan Ma, Qishi Zhan, Dehan Kong, Guohao Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.16251)\|[Project](https://cad-world.github.io) |
| **[OSWorld 2.0](https://github.com/xlang-ai/OSWorld-V2)** | arXiv<br><sup>2026</sup> | OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks <br> <sup><sub>*Mengqi Yuan, Zilong Zhou, Xinzhuang Xiong, Weiming Wu, Jiayang Sun, Jiamin Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.29537)\|[Code](https://github.com/xlang-ai/OSWorld-V2) |
| **[MacAgentBench](https://github.com/JetAstra/MacAgentBench)** | arXiv<br><sup>2026</sup> | MacAgentBench: Benchmarking AI Agents on Real-World macOS Desktop <br> <sup><sub>*Yikun Fu, Bowen Fu, Zhenyu Wu, Shuang Cheng, Xiaowei Sun, Bowen Yang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.22557)\|[Code](https://github.com/JetAstra/MacAgentBench) |
| **[WeaveBench](https://github.com/weavebench/WeaveBench)** | arXiv<br><sup>2026</sup> | WeaveBench: A Long-Horizon, Real-World Benchmark for Computer-Use Agents with Hybrid Interfaces <br> <sup><sub>*Wanli Li, Bowen Zhou, Yunyao Yu, Zhou Xu, Yifan Yang, Dongsheng Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.09426)\|[Code](https://github.com/weavebench/WeaveBench) |
| **[SaaS-Bench](https://github.com/UniPat-AI/SaaS-Bench)** | arXiv<br><sup>2026</sup> | SaaS-Bench: Can Computer-Use Agents Leverage Real-World SaaS to Solve Professional Workflows? <br> <sup><sub>*Kean Shi, Zihang Li, Tianyi Ma, Zengji Tu, Jialong Wu, Xinbo Xu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2605.15777)\|[Code](https://github.com/UniPat-AI/SaaS-Bench) |
| **[WindowsWorld](https://github.com/HITsz-TMG/WindowsWorld)** | arXiv<br><sup>2026</sup> | WindowsWorld: A Process-Centric Benchmark of Autonomous GUI Agents in Professional Cross-Application Environments <br> <sup><sub>*Jinchao Li, Yunxin Li, Chenrui Zhao, Zhenran Xu, Baotian Hu, Min Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2604.27776)\|[Code](https://github.com/HITsz-TMG/WindowsWorld) |
| **EntWorld** | arXiv<br><sup>2026</sup> | EntWorld: A Holistic Environment and Benchmark for Verifiable Enterprise GUI Agents <br> <sup><sub>*Ying Mo, Yu Bai, Dapeng Sun, Yuqian Shi, Yukai Miao, Li Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2601.17722)\|Code |
| **[macOSWorld](https://github.com/showlab/macosworld)** | NeurIPS<br><sup>2025</sup> | macOSWorld: A Multilingual Interactive Benchmark for GUI Agents <br> <sup><sub>*Pei Yang, Hai Ci, Mike Zheng Shou*</sub></sup> | [Paper](https://arxiv.org/abs/2506.04135)\|[Code](https://github.com/showlab/macosworld) |
| **[TheAgentCompany](https://github.com/TheAgentCompany/TheAgentCompany)** | NeurIPS<br><sup>2025</sup> | TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks <br> <sup><sub>*Frank F. Xu, Yufan Song, Boxuan Li, Yuxuan Tang, Kritanjali Jain, Mengxue Bao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2412.14161)\|[Code](https://github.com/TheAgentCompany/TheAgentCompany) |
| **[WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena)** | ICML<br><sup>2025</sup> | Windows Agent Arena: Evaluating Multi-Modal OS Agents at Scale <br> <sup><sub>*Rogerio Bonatti, Dan Zhao, Francesco Bonacci, Dillon Dupont, Sara Abdali, Yinheng Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2409.08264)\|[Code](https://github.com/microsoft/WindowsAgentArena) |
| **[OSUniverse](https://github.com/agentsea/osuniverse)** | arXiv<br><sup>2025</sup> | OSUniverse: Benchmark for Multimodal GUI-navigation AI Agents <br> <sup><sub>*Mariya Davydova, Daniel Jeffries, Patrick Barker, Arturo Márquez Flores, Sinéad Ryan*</sub></sup> | [Paper](https://arxiv.org/abs/2505.03570)\|[Code](https://github.com/agentsea/osuniverse) |
| **[WorldGUI](https://github.com/showlab/WorldGUI)** | arXiv<br><sup>2025</sup> | WorldGUI: An Interactive Benchmark for Desktop GUI Automation from Any Starting Point <br> <sup><sub>*Henry Hengyuan Zhao, Kaiming Yang, Wendi Yu, Difei Gao, Mike Zheng Shou*</sub></sup> | [Paper](https://arxiv.org/abs/2502.08047)\|[Code](https://github.com/showlab/WorldGUI) |
| **[Spider2-V](https://github.com/xlang-ai/Spider2-V)** | NeurIPS<br><sup>2024</sup> | Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows? <br> <sup><sub>*Ruisheng Cao, Fangyu Lei, Haoyuan Wu, Jixuan Chen, Yeqiao Fu, Hongcheng Gao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2407.10956)\|[Code](https://github.com/xlang-ai/Spider2-V) |
| **[VideoGUI](https://github.com/showlab/videogui)** | NeurIPS<br><sup>2024</sup> | VideoGUI: A Benchmark for GUI Automation from Instructional Videos <br> <sup><sub>*Kevin Qinghong Lin, Linjie Li, Difei Gao, Qinchen WU, Mingyi Yan, Zhengyuan Yang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.10227)\|[Code](https://github.com/showlab/videogui) |
| **[OSWorld](https://github.com/xlang-ai/OSWorld)** | NeurIPS<br><sup>2024</sup> | OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments <br> <sup><sub>*Tianbao Xie, Danyang Zhang, Jixuan Chen, Xiaochuan Li, Siheng Zhao, Ruisheng Cao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2404.07972)\|[Code](https://github.com/xlang-ai/OSWorld) |
| **[AssistGUI](https://github.com/showlab/assistgui)** | CVPR<br><sup>2024</sup> | ASSISTGUI: Task-Oriented Desktop Graphical User Interface Automation <br> <sup><sub>*Difei Gao, Lei Ji, Zechen Bai, Mingyu Ouyang, Peiran Li, Dongxing Mao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2312.13108)\|[Code](https://github.com/showlab/assistgui) |
| **OmniACT** | ECCV<br><sup>2024</sup> | OmniACT: A Dataset and Benchmark for Enabling Multimodal Generalist Autonomous Agents for Desktop and Web <br> <sup><sub>*Raghav Kapoor, Yash Parag Butala, Melisa Russak, Jing Yu Koh, Kiran Kamble, Waseem Alshikh, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2402.17553)\|Code |
| **[OfficeBench](https://github.com/zlwang-cs/OfficeBench)** | arXiv<br><sup>2024</sup> | OfficeBench: Benchmarking Language Agents across Multiple Applications for Office Automation <br> <sup><sub>*Zilong Wang, Yuedong Cui, Li Zhong, Zimin Zhang, Da Yin, Bill Yuchen Lin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2407.19056)\|[Code](https://github.com/zlwang-cs/OfficeBench) |


<h4 id="bench-cross">- Cross-platform</h4>

| **Name** | **Pub.** | **Title** | **Links** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[OS-Omni](https://github.com/OS-Copilot/OS-Omni)** | NeurIPS<br><sup>2026</sup> | OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms <br> <sup><sub>*Hui Shen, Yunta Hsieh, Jianing Ma, Zhuoran Yin, Zhuhan Bao, Ziyuan Liu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2611.34232)\|[Code](https://github.com/OS-Copilot/OS-Omni) |
| **[GUITAR](https://github.com/sqzhang-lazy/GUITAR)** | NeurIPS<br><sup>2026</sup> | GUITAR: Structured Failure Diagnosis of GUI Agents via State Transitions <br> <sup><sub>*Shaoqing Zhang, Kehai Chen, Xuefeng Bai, Zhuosheng Zhang, Pengfei Zhang, Yang Xiang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2609.34113)\|[Code](https://github.com/sqzhang-lazy/GUITAR) |
| **Argus** | NeurIPS<br><sup>2026</sup> | Uncertainty Quantification for Computer-Use Agents: A Benchmark across Vision-Language Models and GUI Grounding Datasets <br> <sup><sub>*Divake Kumar, Sina Tayebati, Devashri Naik, Amanda Sofie Rios, Nilesh Ahuja, Omesh Tickoo, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2606.25760)\|Code |
| **GUIDE** | CVPR<br><sup>2026</sup> | GUIDE: A Benchmark for Understanding and Assisting Users in Open-Ended GUI Tasks <br> <sup><sub>*Saelyne Yang, Jaesang Yu, Yi-Hao Peng, Kevin Qinghong Lin, Jae Won Cho, Yale Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2603.25864)\|[Project](https://guide-bench.github.io) |
| **[Graph2Eval](https://github.com/YurunChen/Graph2Eval)** | CVPR<br><sup>2026</sup> | Graph2Eval: Automatic Multimodal Task Generation for Agents via Knowledge Graphs <br> <sup><sub>*Yurun Chen, Xavier Hu, Yuhan Liu, Ziqi Wang, Zeyi Liao, Lin Chen, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2510.00507)\|[Code](https://github.com/YurunChen/Graph2Eval) |
| **NaturalGAIA** | ACL<br><sup>2026</sup> | NaturalGAIA: A Verifiable Benchmark and Hierarchical Framework for Long-Horizon GUI Tasks <br> <sup><sub>*Zihan Zheng, Tianle Cui, Taoran Wang, Fengtao Wang, Jiahui Pan, Lewei He, et al.*</sub></sup> | [Paper](https://aclanthology.org/2026.acl-long.2207/)\|Code |
| **[ComponentBench](https://github.com/TianchenGuan/ComponentBench)** | COLM<br><sup>2026</sup> | ComponentBench: Diagnosing Component-Level Failures in Computer-Use Agents <br> <sup><sub>*Tianchen Guan, Xinlei Lin, Royce Cheng-Yue, Xiangjun Wang, Shuyan Zhou*</sub></sup> | [Paper](https://arxiv.org/abs/2608.18307)\|[Code](https://github.com/TianchenGuan/ComponentBench) |
| **[FedGUI](https://github.com/wwh0411/FedGUI)** | ACL Findings<br><sup>2026</sup> | FedGUI: Benchmarking Federated GUI Agents across Heterogeneous Platforms, Devices, and Operating Systems <br> <sup><sub>*Wenhao Wang, Haoting Shi, Mengying Yuan, Yiquan Lin, Panrong Tong, Hanzhang Zhou, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.14956)\|[Code](https://github.com/wwh0411/FedGUI) |
| **UniGUI-Bench** | EMNLP Findings<br><sup>2026</sup> | UniGUI-Bench: A Real-World Diagnostic Benchmark — What Capabilities Do GUI Agents Most Need? <br> <sup><sub>*Jiaxing Liu, Ruoqi Sun, Liya Ma, FengJiao Chen, Ziwen Wang, Xuezhi Cao*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-emnlp.2288/)\|[Data](https://huggingface.co/datasets/AGI-Eval/UniGUI-Bench) |
| **[CUA-Recovery](https://github.com/xu-hu-2002/CUA-Recovery)** | arXiv<br><sup>2026</sup> | CUA-Recovery: Benchmarking Error Recovery in Long-Horizon Computer-Use Agents <br> <sup><sub>*Xu Hu, Haoming Li, Yuxiang Wang, Jinxin Yang, Kangshuo Li, Licheng Wang, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2610.27645)\|[Code](https://github.com/xu-hu-2002/CUA-Recovery) |
| **ADeptS-Bench** | arXiv<br><sup>2026</sup> | ADeptS-Bench: Measuring the Trustworthiness of Computer Use Agents Across Devices <br> <sup><sub>*Joy Chen, Alejandro Castillejo Munoz, Pierluca D'Oro, Yuxuan Sun, Chloe Evans, Joseph Tighe*</sub></sup> | [Paper](https://arxiv.org/abs/2608.26204)\|Code |
| **[VisualAgentBench](https://github.com/THUDM/VisualAgentBench)** | ICLR<br><sup>2025</sup> | VisualAgentBench: Towards Large Multimodal Models as Visual Foundation Agents <br> <sup><sub>*Xiao Liu, Tianjie Zhang, Yu Gu, Iat Long Iong, Yifan Xu, Xixuan Song, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2408.06327)\|[Code](https://github.com/THUDM/VisualAgentBench) |
| **[GUI-World](https://github.com/Dongping-Chen/GUI-World)** | ICLR<br><sup>2025</sup> | GUI-World: A Video Benchmark and Dataset for Multimodal GUI-oriented Understanding <br> <sup><sub>*Dongping Chen, Yue Huang, Siyuan Wu, Jingyu Tang, Liuyi Chen, Yilin Bai, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2406.10819)\|[Code](https://github.com/Dongping-Chen/GUI-World) |
| **[AgentStudio](https://github.com/SkyworkAI/agent-studio)** | ICLR<br><sup>2025</sup> | AgentStudio: A Toolkit for Building General Virtual Agents <br> <sup><sub>*Longtao Zheng, Zhiyuan Huang, Zhenghai Xue, Xinrun Wang, Bo An, Shuicheng Yan*</sub></sup> | [Paper](https://arxiv.org/abs/2403.17918)\|[Code](https://github.com/SkyworkAI/agent-studio) |
| **[CRAB](https://github.com/camel-ai/crab)** | ACL Findings<br><sup>2025</sup> | CRAB: Cross-environment Agent Benchmark for Multimodal Language Model Agents <br> <sup><sub>*Tianqi Xu, Linyao Chen, Dai-Jie Wu, Yanjun Chen, Zecheng Zhang, Xiang Yao, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2407.01511)\|[Code](https://github.com/camel-ai/crab) |


<h4 id="bench-grounding">- GUI Grounding & Understanding</h4>

> ScreenSpot, ScreenSpot-v2 and OSWorld-G are introduced together with SeeClick, OS-Atlas and Jedi respectively (see [GUI Grounding](#gui-grounding)).

| **Name** | **Pub.** | **Title** | **Links** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[MedSPOT](https://github.com/Tajamul21/MedSPOT)** | ECCV<br><sup>2026</sup> | MedSPOT: A Workflow-Aware Sequential Grounding Benchmark for Clinical GUI <br> <sup><sub>*Rozain Shakeel, Abdul Ali, Muneeb Ganie, Tausifa Jan Saleem, Tajamul Ashraf*</sub></sup> | [Paper](https://arxiv.org/abs/2603.19993)\|[Code](https://github.com/Tajamul21/MedSPOT) |
| **MPR-GUI-Bench** | ACL<br><sup>2026</sup> | MPR-GUI: Benchmarking and Enhancing Multilingual Perception and Reasoning in GUI Agents <br> <sup><sub>*Ruihan Chen, Qiming Li, Xiaocheng Feng, Weihong Zhong, Xiaoliang Yang, Yuxuan Gu, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2512.00756)\|Code |
| **IGG** | EMNLP<br><sup>2026</sup> | IGG: A Benchmark for Interactive GUI Grounding under Visibility Constraints <br> <sup><sub>*Kyeongseon Kim, Jiyeon Son, Tae-Hyun Oh*</sub></sup> | [Paper](https://arxiv.org/abs/2610.32536)\|[Project](https://igg-bench.github.io/) |
| **ScreenHaystack** | EMNLP<br><sup>2026</sup> | ScreenHaystack: Finding Blind Zones in GUI Grounding <br> <sup><sub>*Chenyue Li, Xiaoxiao Sun, Yubo Deng, Qinlin Zhao, Serena Yeung-Levy, Yuhui Zhang*</sub></sup> | [Paper](https://arxiv.org/abs/2609.32036)\|Code |
| **[GUI-Primitives](https://github.com/Abrar2652/gui-primitives)** | EMNLP<br><sup>2026</sup> | GUI-Primitives: Diagnosing Spatial Reasoning Failures in Vision-Language GUI Grounding <br> <sup><sub>*Md Abrar Jahin, Md Rizwan Parvez*</sub></sup> | [Paper](https://arxiv.org/abs/2608.21832)\|[Code](https://github.com/Abrar2652/gui-primitives) |
| **AniMINT** | ACL Findings<br><sup>2026</sup> | Beyond Screenshots: Evaluating VLMs’ Understanding of UI Animations <br> <sup><sub>*Chen Liang, Xirui Jiang, Naihao Deng, Eytan Adar, Anhong Guo*</sub></sup> | [Paper](https://aclanthology.org/2026.findings-acl.629/)\|Code |
| **Desktop-Delta Bench** | arXiv<br><sup>2026</sup> | Desktop-Delta Bench: Do Computer-Use Models Understand Desktop GUI Transitions? <br> <sup><sub>*Abhishek Pillai, Samir Kumar Nayak, Yuan Chen*</sub></sup> | [Paper](https://arxiv.org/abs/2607.26041)\|Code |
| **DragOn** | arXiv<br><sup>2026</sup> | DragOn: A Benchmark and Dataset for Drag-Based GUI Interactions <br> <sup><sub>*Nathan Bout, Maxime Langevin, Ronan Riochet*</sub></sup> | [Paper](https://arxiv.org/abs/2606.06322)\|Code |
| **[WinDeskGround](https://github.com/ZZZhr-1/WinDeskGround)** | arXiv<br><sup>2026</sup> | WinDeskGround: A Benchmark for Robust GUI Grounding in Complex Multi-Window Desktop Environments <br> <sup><sub>*Haoren Zhao, Tianyi Chen, Zhen Wang*</sub></sup> | [Paper](https://arxiv.org/abs/2605.16402)\|[Code](https://github.com/ZZZhr-1/WinDeskGround) |
| **[FineState-Bench](https://github.com/FengxianJi/FineState-Bench)** | arXiv<br><sup>2026</sup> | FineState-Bench: Benchmarking State-Conditioned Grounding for Fine-grained GUI State Setting <br> <sup><sub>*Fengxian Ji, Jingpu Yang, Zirui Song, Yuanxi Wang, Zhexuan Cui, Yuke Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.27974)\|[Code](https://github.com/FengxianJi/FineState-Bench) |
| **[AutoGUI-v2](https://github.com/ZJULiHongxin/AutoGUI-v2)** | arXiv<br><sup>2026</sup> | AutoGUI-v2: A Comprehensive Multi-Modal GUI Functionality Understanding Benchmark <br> <sup><sub>*Hongxin Li, Xiping Wang, Jingran Su, Zheng Ju, Yuntao Chen, Qing Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2604.24441)\|[Code](https://github.com/ZJULiHongxin/AutoGUI-v2) |
| **GUI-Perturbed** | arXiv<br><sup>2026</sup> | GUI-Perturbed: Domain Randomization Reveals Systematic Brittleness in GUI Grounding Models <br> <sup><sub>*Yangyue Wang, Harshvardhan Sikka, Yash Mathur, Tony Zhou, Jinu Nyachhyon, Pranav Guruprasad*</sub></sup> | [Paper](https://arxiv.org/abs/2604.14262)\|Code |
| **UI-Vision** | ICML<br><sup>2025</sup> | UI-Vision: A Desktop-centric GUI Benchmark for Visual Perception and Interaction <br> <sup><sub>*Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Juan A. Rodriguez, Montek Kalsi, Rabiul Awal, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2503.15661)\|Code |
| **[ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding)** | ACM MM<br><sup>2025</sup> | ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use <br> <sup><sub>*Kaixin Li, Ziyang Meng, Hongzhan Lin, Ziyang Luo, Yuchen Tian, Jing Ma, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2504.07981)\|[Code](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) |
| **[MMBench-GUI](https://github.com/open-compass/MMBench-GUI)** | arXiv<br><sup>2025</sup> | MMBench-GUI: Hierarchical Multi-Platform Evaluation Framework for GUI Agents <br> <sup><sub>*Xuehui Wang, Zhenyu Wu, JingJing Xie, Zichen Ding, Bowen Yang, Zehao Li, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2507.19478)\|[Code](https://github.com/open-compass/MMBench-GUI) |
| **[WebUI](https://github.com/js0nwu/webui)** | CHI<br><sup>2023</sup> | WebUI: A Dataset for Enhancing Visual UI Understanding with Web Semantics <br> <sup><sub>*Jason Wu, Siyan Wang, Siman Shen, Yi-Hao Peng, Jeffrey Nichols, Jeffrey P. Bigham*</sub></sup> | [Paper](https://arxiv.org/abs/2301.13280)\|[Code](https://github.com/js0nwu/webui) |
| **MoTIF** | ECCV<br><sup>2022</sup> | A Dataset for Interactive Vision-Language Navigation with Unknown Command Feasibility <br> <sup><sub>*Andrea Burns, Deniz Arsan, Sanjna Agrawal, Ranjitha Kumar, Kate Saenko, Bryan A. Plummer*</sub></sup> | [Paper](https://arxiv.org/abs/2202.02312)\|Code |
| **ScreenQA** | arXiv<br><sup>2022</sup> | ScreenQA: Large-Scale Question-Answer Pairs over Mobile App Screenshots <br> <sup><sub>*Yu-Chung Hsiao, Fedir Zubach, Gilles Baechler, Srinivas Sunkara, Victor Carbune, Jason Lin, et al.*</sub></sup> | [Paper](https://arxiv.org/abs/2209.08199)\|Code |
| **Screen2Words** | UIST<br><sup>2021</sup> | Screen2Words: Automatic Mobile UI Summarization with Multimodal Learning <br> <sup><sub>*Bryan Wang, Gang Li, Xin Zhou, Zhourong Chen, Tovi Grossman, Yang Li*</sub></sup> | [Paper](https://arxiv.org/abs/2108.03353)\|Code |
| **Widget Captioning** | EMNLP<br><sup>2020</sup> | Widget Captioning: Generating Natural Language Description for Mobile User Interface Elements <br> <sup><sub>*Yang Li, Gang Li, Luheng He, Jingjie Zheng, Hong Li, Zhiwei Guan*</sub></sup> | [Paper](https://arxiv.org/abs/2010.04295)\|[Data](https://github.com/google-research-datasets/widget-caption) |


</details>


--------------------------------------------------------------------------------------


<h2 id="projects">🛠️ Open-source Projects</h2>

| **Project** | **Description** |
| :------ | :------ |
| [browser-use](https://github.com/browser-use/browser-use) ![GitHub stars](https://img.shields.io/github/stars/browser-use/browser-use?style=social) | Make websites accessible for AI agents; LLM-driven browser automation |
| [UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop) ![GitHub stars](https://img.shields.io/github/stars/bytedance/UI-TARS-desktop?style=social) | Desktop app & Agent TARS stack built on UI-TARS models |
| [Agent S](https://github.com/simular-ai/Agent-S) ![GitHub stars](https://img.shields.io/github/stars/simular-ai/Agent-S?style=social) | Open agentic framework for computer use (Agent S / S2 / S3) |
| [UFO](https://github.com/microsoft/UFO) ![GitHub stars](https://img.shields.io/github/stars/microsoft/UFO?style=social) | Microsoft's UI-focused agent / Desktop AgentOS for Windows |
| [Mobile-Agent](https://github.com/X-PLUG/MobileAgent) ![GitHub stars](https://img.shields.io/github/stars/X-PLUG/MobileAgent?style=social) | Mobile-Agent family (v1/v2/v3, -E, PC-Agent, GUI-Owl) |
| [OmniParser](https://github.com/microsoft/OmniParser) ![GitHub stars](https://img.shields.io/github/stars/microsoft/OmniParser?style=social) | Screen parsing tool for pure-vision GUI agents (OmniTool included) |
| [Cua](https://github.com/trycua/cua) ![GitHub stars](https://img.shields.io/github/stars/trycua/cua?style=social) | Open-source infrastructure (sandboxes, SDKs) for computer-use agents |
| [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) ![GitHub stars](https://img.shields.io/github/stars/OpenInterpreter/open-interpreter?style=social) | Natural-language interface for computers |
| [Self-Operating Computer](https://github.com/OthersideAI/self-operating-computer) ![GitHub stars](https://img.shields.io/github/stars/OthersideAI/self-operating-computer?style=social) | Framework that lets multimodal models operate a computer |
| [Midscene.js](https://github.com/web-infra-dev/midscene) ![GitHub stars](https://img.shields.io/github/stars/web-infra-dev/midscene?style=social) | Vision-driven UI automation for Web, Android and more |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) ![GitHub stars](https://img.shields.io/github/stars/Skyvern-AI/skyvern?style=social) | Browser workflow automation with LLMs and computer vision |
| [Stagehand](https://github.com/browserbase/stagehand) ![GitHub stars](https://img.shields.io/github/stars/browserbase/stagehand?style=social) | AI browser automation framework |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) ![GitHub stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?style=social) | MCP server that exposes browser automation to LLMs |
| [Computer Use OOTB](https://github.com/showlab/computer_use_ootb) ![GitHub stars](https://img.shields.io/github/stars/showlab/computer_use_ootb?style=social) | Out-of-the-box GUI agent for Windows & macOS |
| [OSWorld](https://github.com/xlang-ai/OSWorld) ![GitHub stars](https://img.shields.io/github/stars/xlang-ai/OSWorld?style=social) | Real-computer benchmark & environment for multimodal agents |
| [AndroidWorld](https://github.com/google-research/android_world) ![GitHub stars](https://img.shields.io/github/stars/google-research/android_world?style=social) | Dynamic Android benchmarking environment |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) ![GitHub stars](https://img.shields.io/github/stars/ServiceNow/BrowserGym?style=social) | Gym environment unifying web agent benchmarks |


<h2 id="products">🏢 Commercial Systems</h2>

| **Organization** | **System** |
| :------ | :------ |
| Anthropic | [Claude Computer Use](https://www.anthropic.com/news/3-5-models-and-computer-use) |
| OpenAI | [Computer-Using Agent (Operator)](https://openai.com/index/computer-using-agent/) |
| Google DeepMind | [Gemini 2.5 Computer Use](https://blog.google/technology/google-deepmind/gemini-computer-use-model/) |
| Google DeepMind | [Project Mariner](https://deepmind.google/models/project-mariner/) |


--------------------------------------------------------------------------------------


<h2 id="reference">📎 Related Awesome Lists</h2>

- [GUI Agents Paper List (OSU NLP)](https://github.com/OSU-NLP-Group/GUI-Agents-Paper-List)
- [Awesome GUI Agent (Show Lab)](https://github.com/showlab/Awesome-GUI-Agent)
- [Awesome Computer Use (ACU)](https://github.com/francedot/acu)
- [LLM-Brained GUI Agents Survey](https://github.com/vyokky/LLM-Brained-GUI-Agents-Survey)
- [OS Agents Survey](https://github.com/OS-Agent-Survey/OS-Agent-Survey)
- [Awesome GUI Agent Security](https://github.com/Yuxuan2003/Awesome-GUI-Agent-Security)
- [Awesome Backdoor in Agent](https://github.com/Robin-WZQ/Awesome-Backdoor-in-Agent)
- [Awesome Backdoor on LMMs](https://github.com/Robin-WZQ/Awesome-Backdoor-on-LMMs)
- [Backdoor Learning Resources](https://github.com/THUYimingLi/backdoor-learning-resources)
- [Awesome Backdoor in Deep Learning](https://github.com/zihao-ai/Awesome-Backdoor-in-Deep-Learning)
- [Awesome Data Poisoning and Backdoor Attacks](https://github.com/penghui-yang/awesome-data-poisoning-and-backdoor-attacks)
- [Awesome LVLM Attack](https://github.com/liudaizong/Awesome-LVLM-Attack)
- [Awesome Large Model Safety](https://github.com/xingjunm/Awesome-Large-Model-Safety)


<h2>🤝 Contributing</h2>

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format, then open a pull request or an issue.


<h2>⭐ Star History</h2>

[![Star History Chart](https://api.star-history.com/svg?repos=farewellIamLoser/awesome-gui-agent&type=date&legend=top-left)](https://www.star-history.com/#farewellIamLoser/awesome-gui-agent&type=date&legend=top-left)
