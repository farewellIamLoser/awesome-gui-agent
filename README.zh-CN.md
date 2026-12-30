<div align="center">
  <h1>Awesome GUI Agent</h1>
  <p><b>GUI 智能体</b>与<b>计算机使用智能体</b>（Computer-Use Agents）的论文、基准与资源精选合集</p>
  <p><a href="README.md">English</a> · <b>简体中文</b></p>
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

> 一份持续更新的 **GUI 智能体**论文、代码与基准精选列表。GUI 智能体是基于（多模态）大模型、能像人一样感知屏幕并操作 **Web、移动端和桌面**界面的智能体。内容涵盖：
> - 原生 GUI 智能体模型与 GUI 定位
> - 面向 Web / 移动端 / 桌面的智能体框架（提示、多智能体、记忆）
> - GUI 智能体的强化学习、数据合成与世界模型
> - 计算机使用智能体的基准、数据集与安全
> - GUI 智能体、LLM 智能体与 VLM 的后门攻击与防御
>
> 📌 标题后的行内标签（如 `移动端`）表示主要平台；灰色徽章（如 <sub>![ScreenSpot](https://img.shields.io/badge/ScreenSpot-grey)</sub>）表示该论文提出的数据集 / 基准。不带链接的 **代码** 表示代码尚未开源（或我们还没找到）。**项目主页** 指向项目页面，**数据** 指向数据集发布页。论文标题、作者和会议名保留英文，方便检索。
>
> 🗓️ 2026 年更新中新增论文的会议信息取自作者的 arXiv 备注（核对日期 2026-11-28）；尚未被录用的工作以及 workshop 论文均标注为 arXiv。2026.12 新会议补充中加入的论文直接取自官方论文集或录用列表（核对日期 2026-12-02）。
>
> 🔄 持续更新。有遗漏的论文？欢迎提交 issue 或 PR（见 [CONTRIBUTING.md](CONTRIBUTING.md)）。


<details>
<summary><strong>:loudspeaker: 最新动态</strong></summary>

- 2026.12 · **新会议论文补充**（新增 182 篇）：从 NeurIPS 2026、ICML 2026、ECCV 2026、COLM 2026、ACL 2026、EMNLP 2026、IJCAI 2026、USENIX Security 2026 与 WACV 2027 的官方论文集 / 录用列表中补充 133 篇 GUI 智能体论文和 49 篇后门论文
- 2026.11 · 为 54 篇论文补充代码 / 项目主页链接（来自 arXiv 作者注和 Hugging Face 论文页，逐个核验可访问）
- 2026.11 · 新增简体中文版（本页），与 [English](README.md) 版内容一一对应
- 2026.11 · 为每个类别新增 Mermaid **思维导图**（综述、模型、定位、框架、世界模型、强化学习、数据、安全、后门与基准）
- 2026.11 · **2026 年更新**（新增 260 篇）：为每个 GUI 智能体话题补充 2026 年的工作（综述、原生模型、定位、框架、世界模型、强化学习、数据与环境、安全及全部基准），涵盖 ICLR / CVPR / ICML / ACL / ECCV / NeurIPS / EMNLP 2026 与 2026 年 arXiv 预印本；世界模型、数据与安全三节改为按年份分组
- 2026.11 · 新增 **后门攻击与防御** 一节（214 篇）：GUI 智能体后门、无数据植入、仅标签投毒、状态触发后门、检测与基准，以及具身 / VLA、LVLM 和 CLIP 后门
- 2026.11 · 首次发布：164 篇论文，涵盖综述、模型、定位、框架、强化学习、数据、世界模型、基准与安全（截至 ICLR 2026、AAAI 2026、CVPR 2026、ACL 2026）
</details>


--------------------------------------------------------------------------------------

<!--TOC-->

## 📋 目录
- [近期精选论文](#featured)
- [综述论文](#survey-papers)
- **模型**
  - [原生 GUI 智能体模型](#native-models)
  - [GUI 定位与屏幕理解](#gui-grounding)
- **智能体系统**
  - [智能体框架（提示 / 多智能体 / 记忆）](#agent-frameworks)
  - [世界模型与规划](#world-models)
- **训练**
  - [强化学习与自我进化](#reinforcement-learning)
  - [数据与轨迹合成](#data-synthesis)
- [安全与攻防](#safety)
- **后门攻击与防御**
  - [GUI / 移动端 / 计算机使用智能体](#bd-gui)
  - [通用 LLM 智能体与 VLM](#bd-agent)
  - [无需训练数据的植入](#bd-nodata)
  - [干净输入、仅标签投毒](#bd-label)
  - [输入之外的触发器](#bd-state)
  - [检测、防御与基准](#bd-defense)
  - [具身与 VLA 智能体](#bd-embodied)
  - [大型视觉-语言模型](#bd-lvlm)
  - [视觉-语言预训练（CLIP）](#bd-clip)
- **基准与数据集**
  - [Web](#bench-web)
  - [移动端](#bench-mobile)
  - [桌面 / 操作系统](#bench-desktop)
  - [跨平台](#bench-cross)
  - [GUI 定位与理解](#bench-grounding)
- [开源项目](#projects)
- [商业系统](#products)
- [相关 Awesome 列表](#reference)


--------------------------------------------------------------------------------------


<h2 id="featured">🔥 近期精选论文</h2>

<!-- Venue chip colours: NeurIPS bf3989 · ICML 8250df · ICLR 1f6feb · CVPR d1242f · ICCV e16f24 · ECCV a40e26 · ACL b8860b · AAAI 6e40c9 · TMLR 0e8a6b · COLM 1b7f8c · ACMMM c2410c -->

| **会议** | **论文** | **链接** |
| :------: | :----------------------------------------------------------- | :------: |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks** `OSWorld 2.0` <br><sub>Mengqi Yuan, Zilong Zhou, Xinzhuang Xiong, Weiming Wu, Jiayang Sun, Jiamin Song, et al.</sub> | [论文](https://arxiv.org/abs/2606.29537) · [代码](https://github.com/xlang-ai/OSWorld-V2) |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **Qwen-CUA: Native Computer Use for (almost) Everything** `Qwen-CUA` <br><sub>Dunjie Lu, Shuai Bai, Tianyi Bai, Sicheng Fan, Chang Gao, Jian Guan, et al.</sub> | [论文](https://arxiv.org/abs/2608.02352) · 代码 |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents** `GUI-Owl-1.5` <br><sub>Haiyang Xu, Xi Zhang, Haowei Liu, Junyang Wang, Zhaozai Zhu, Shengjie Zhou, et al.</sub> | [论文](https://arxiv.org/abs/2602.16855) · [代码](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-v3.5) |
| ![arXiv 2026](https://img.shields.io/badge/arXiv-2026-b31b1b?style=flat-square) | **UI-Venus-2 Technical Report** `UI-Venus-2` <br><sub>Venus Team, Zhuohan Cai, Haoxing Chen, Jiaxuan Chen, Weizhi Chen, Changlong Gao, et al.</sub> | [论文](https://arxiv.org/abs/2609.00028) · [项目主页](https://ui-venus.github.io/UI-Venus-2/) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **Grounding Computer Use Agents on Human Demonstrations** `GroundCUA` <br><sub>Aarash Feizi, Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Kaixin Li, Rabiul Awal, et al.</sub> | [论文](https://arxiv.org/abs/2511.07332) · [代码](https://github.com/ServiceNow/GroundCUA) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments** `RedTeamCUA` <br><sub>Zeyi Liao, Jaylen Jones, Linxi Jiang, Yuting Ning, Eric Fosler-Lussier, Yu Su, et al.</sub> | [论文](https://arxiv.org/abs/2505.21936) · [代码](https://github.com/OSU-NLP-Group/RedTeamCUA) |
| ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) | **UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning** `UI-TARS-2` <br><sub>Haoming Wang, Haoyang Zou, Huatong Song, Jiazhan Feng, Junjie Fang, Junting Lu, et al.</sub> | [论文](https://arxiv.org/abs/2509.02544) · [代码](https://github.com/bytedance/UI-TARS) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **OpenCUA: Open Foundations for Computer-Use Agents** `OpenCUA` <br><sub>Xinyuan Wang, Bowen Wang, Dunjie Lu, Junlin Yang, Tianbao Xie, Junli Wang, et al.</sub> | [论文](https://arxiv.org/abs/2508.09123) · [代码](https://github.com/xlang-ai/OpenCUA) |
| ![TMLR 2026](https://img.shields.io/badge/TMLR-2026-0e8a6b?style=flat-square) | **Scaling Agents for Computer Use** `Agent S3` <br><sub>Gonzalo Gonzalez-Pumariega, Vincent Tu, Chih-Lun Lee, Jiachen Yang, Ang Li, Xin Eric Wang</sub> | [论文](https://arxiv.org/abs/2510.02250) · [代码](https://github.com/simular-ai/Agent-S) |
| ![CVPR 2026](https://img.shields.io/badge/CVPR-2026-d1242f?style=flat-square) | **UI-AGILE: Advancing GUI Agents with Effective Reinforcement Learning and Precise Inference-Time Grounding** `UI-AGILE` <br><sub>Shuquan Lian, Yuhang Wu, Jia Ma, Yifan Ding, Zihan Song, Bingqi Chen, et al.</sub> | [论文](https://arxiv.org/abs/2507.22025) · [代码](https://github.com/KDEGroup/UI-AGILE) |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **CoAct-1: Computer-using Multi-Agent System with Coding Actions** `CoAct-1` <br><sub>Linxin Song, Yutong Dai, Viraj Prabhu, Jieyu Zhang, Taiwei Shi, Li Li, et al.</sub> | [论文](https://arxiv.org/abs/2508.03923) · 代码 |
| ![ICLR 2026](https://img.shields.io/badge/ICLR-2026-1f6feb?style=flat-square) | **ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows** `ScienceBoard` <br><sub>Qiushi Sun, Zhoumianze Liu, Chang Ma, Zichen Ding, Fangzhi Xu, Zhangyue Yin, et al.</sub> | [论文](https://arxiv.org/abs/2505.19897) · [代码](https://github.com/OS-Copilot/ScienceBoard) |
| ![arXiv 2025](https://img.shields.io/badge/arXiv-2025-b31b1b?style=flat-square) | **Mobile-Agent-v3: Fundamental Agents for GUI Automation** `GUI-Owl` <br><sub>Jiabo Ye, Xi Zhang, Haiyang Xu, Haowei Liu, Junyang Wang, Zhaoqing Zhu, et al.</sub> | [论文](https://arxiv.org/abs/2508.15144) · [代码](https://github.com/X-PLUG/MobileAgent) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **Scaling Computer-Use Grounding via User Interface Decomposition and Synthesis** `Jedi` <br><sub>Tianbao Xie, Jiaqi Deng, Xiaochuan Li, Junlin Yang, Haoyuan Wu, Jixuan Chen, et al.</sub> | [论文](https://arxiv.org/abs/2505.13227) · [代码](https://github.com/xlang-ai/OSWorld-G) |
| ![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-bf3989?style=flat-square) | **GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents** `GUI-Actor` <br><sub>Qianhui Wu, Kanzhi Cheng, Rui Yang, Chaoyun Zhang, Jianwei Yang, Huiqiang Jiang, et al.</sub> | [论文](https://arxiv.org/abs/2506.03143) · [代码](https://github.com/microsoft/GUI-Actor) |
| ![ACM MM 2025](https://img.shields.io/badge/ACM_MM-2025-c2410c?style=flat-square) | **ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use** `ScreenSpot-Pro` <br><sub>Kaixin Li, Ziyang Meng, Hongzhan Lin, Ziyang Luo, Yuchen Tian, Jing Ma, et al.</sub> | [论文](https://arxiv.org/abs/2504.07981) · [代码](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) |


--------------------------------------------------------------------------------------


<details open>
<summary><h2 id="survey-papers">📚 综述论文</h2></summary>

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((GUI 智能体综述))
    通用 GUI 与 OS 智能体
      OS Agents
      GUI Agents: A Survey
      LLM-Brained GUI Agents
      Agents for Computer Use
      MLLM-based GUI Agents
      GUI Agents with Foundation Models
    移动与个人智能体
      Multimodal Mobile Agents
      Personal LLM Agents
      Darwin Mobile Agent
    训练与自我进化
      Reinforcement Learning in GUI Agents
      Self-Evolving Multimodal Agents
    可信、效率与工程
      Trustworthy GUI Agents
      Efficient GUI Agents
      Software Engineering for GUI Agents
    世界模型
      Agentic World Modeling
      Text World Models
    屏幕之外
      Multimodal Agentic Frameworks
      Computer-Use to Robot-Use
```

| **年份** | **发表** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| 2026 | JAIR | A Comprehensive Survey of Agents for Computer Use: Foundations, Challenges, and Future Directions <br> <sup><sub>*Pascal J. Sager, Benjamin Meyer, Peng Yan, Rebekka von Wartburg-Kottler, Layan Etaiwi, Aref Enayati, Gabriel Nobel, Ahmed Abdulkadir, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2501.16150) |
| 2026 | TMLR | A Survey on Foundations and Frontiers of Multimodal Agentic Frameworks: Techniques and Applications <br> <sup><sub>*Neel Mokaria, Rishie Raj, Dheeraj Baiju, Xiaoqian Shen, Shraman Pramanick, Kevin Qinghong Lin, Arda Senocak, Mike Zheng Shou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.20379) |
| 2026 | TMLR | Reinforcement Learning in GUI Agents: A Survey Toward Digital Inhabitants <br> <sup><sub>*Junan Hu, Jian Liu, Jingxiang Lai, Jiarui Hu, Yiwei Sheng, Shuang Chen, Jian Li, Dazhao Du, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.27955)\|[资源](https://github.com/Steve2457/Awesome-RL-GUI-Agents) |
| 2026 | arXiv | A Cross-Scenario Survey and Analysis of Self-Evolving Multimodal Agents <br> <sup><sub>*Jingjing Jiang*</sub></sup> | [论文](https://arxiv.org/abs/2611.14256)\|[资源](https://github.com/jingjing12110/SE-MMAgents) |
| 2026 | arXiv | Multimodal Embodied Agents: A Unified Capability-centric Perspective from Computer-Use to Robot-Use <br> <sup><sub>*Yanzhe Chen, Ziyi Yang, Jifeng Zhu, Qiming Huang, Ruihe An, Peiyao Xu, Hesen Yang, Runda Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.30108)\|[资源](https://github.com/showlab/Awesome-Multimodal-Embodied-Agent) |
| 2026 | arXiv | Efficient GUI Agents: A Systems Survey of Observation, Memory, Action, and Runtime Optimization <br> <sup><sub>*Bizhe Bai, Jiakang Yuan, Hongming Wu, Xinyue Wang, Jie Ren, Siyao Chen, Yuchen Ya, Fan Bai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.02309) |
| 2026 | arXiv | Software Engineering for and with GUI Agent <br> <sup><sub>*Shengcheng Yu, Yuchen Ling, Junyang Xing, Quan Zhou, Chunrong Fang, Zhenyu Chen*</sub></sup> | [论文](https://arxiv.org/abs/2608.09278) |
| 2026 | arXiv | Darwin Mobile Agent: A Roadmap for Self-Evolution <br> <sup><sub>*Daniel Beechey, Derek Yuen, Jianheng Liu, Dezhao Luo, Tiantian He, Weilin Luo, Jun Wang, Kun Shao*</sub></sup> | [论文](https://arxiv.org/abs/2606.20622) |
| 2026 | arXiv | Bridging the Agent-World Gap: Text World Models for LLM-based Agents <br> <sup><sub>*Yixia Li, Hongru Wang, Peng Lai, Zhiwen Ruan, He Zhu, Youxin Zhu, Ganlong Zhao, Minda Hu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.09032)\|[资源](https://github.com/sustech-nlp/awesome-text-world-models) |
| 2026 | arXiv | Agentic World Modeling: Foundations, Capabilities, Laws, and Beyond <br> <sup><sub>*Meng Chu, Xuan Billy Zhang, Kevin Qinghong Lin, Lingdong Kong, Jize Zhang, Teng Tu, Weijian Ma, Ziqi Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.22748)\|[资源](https://github.com/matrix-agent/awesome-agentic-world-modeling) |
| 2025 | ACL | OS Agents: A Survey on MLLM-based Agents for General Computing Devices Use <br> <sup><sub>*Xueyu Hu, Tao Xiong, Biao Yi, Zishu Wei, Ruixuan Xiao, Yurun Chen, Jiasheng Ye, Meiling Tao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.04482)\|[资源](https://github.com/OS-Agent-Survey/OS-Agent-Survey) |
| 2025 | ACL Findings | GUI Agents: A Survey <br> <sup><sub>*Dang Nguyen, Jian Chen, Yu Wang, Gang Wu, Namyong Park, Zhengmian Hu, Hanjia Lyu, Junda Wu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.13501) |
| 2025 | arXiv | A Survey on (M)LLM-Based GUI Agents <br> <sup><sub>*Fei Tang, Haolei Xu, Hang Zhang, Siqi Chen, Xingyu Wu, Yongliang Shen, Wenqi Zhang, Guiyang Hou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2504.13865)\|[资源](https://github.com/ZJU-REAL/Awesome-GUI-Agents) |
| 2025 | arXiv | Towards Trustworthy GUI Agents: A Survey <br> <sup><sub>*Yucheng Shi, Wenhao Yu, Jingyuan Huang, Wenlin Yao, Wenhu Chen, Ninghao Liu*</sub></sup> | [论文](https://arxiv.org/abs/2503.23434)\|[资源](https://github.com/sycny/Awesome-Trustworthy-GUI-Agents) |
| 2024 | arXiv | Large Language Model-Brained GUI Agents: A Survey <br> <sup><sub>*Chaoyun Zhang, Shilin He, Jiaxu Qian, Bowen Li, Liqun Li, Si Qin, Yu Kang, Minghua Ma, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.18279)\|[资源](https://github.com/vyokky/LLM-Brained-GUI-Agents-Survey) |
| 2024 | arXiv | GUI Agents with Foundation Models: A Comprehensive Survey <br> <sup><sub>*Shuai Wang, Weiwen Liu, Jingxuan Chen, Yuqi Zhou, Weinan Gan, Xingshan Zeng, Yuhan Che, Shuai Yu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.04890) |
| 2024 | arXiv | Foundations and Recent Trends in Multimodal Mobile Agents: A Survey <br> <sup><sub>*Biao Wu, Yanda Li, Zhiwei Zhang, Yunchao Wei, Meng Fang, Ling Chen*</sub></sup> | [论文](https://arxiv.org/abs/2411.02006)\|[资源](https://github.com/aialt/awesome-mobile-agents) |
| 2024 | arXiv | Personal LLM Agents: Insights and Survey about the Capability, Efficiency and Security <br> <sup><sub>*Yuanchun Li, Hao Wen, Weijun Wang, Xiangyu Li, Yizhen Yuan, Guohong Liu, Jiacheng Liu, Wenxing Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2401.05459)\|[资源](https://github.com/MobileLLM/Personal_LLM_Agents_Survey) |


</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="native-models">🤖 原生 GUI 智能体模型</h2></summary>

> 端到端训练的（多模态）大模型，直接感知截图并输出 GUI 动作。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((原生 GUI 智能体模型))
    基础模型系列
      UI-TARS · UI-TARS-2
      GUI-Owl · GUI-Owl-1.5
      UI-Venus · UI-Venus-1.5 · UI-Venus-2
      Qwen-CUA · Qwen-UI-Agent
      CogAgent · AutoGLM
    开放训练方案与技术栈
      OpenCUA
      ScaleCUA
      OpenGCUA
      OpenMobile-2
      Aguvis
    桌面计算机使用
      EvoCUA · EvoCUA-1.5
      NorthCUA
      OS-Helix
      Mage-VL-Cowork
    移动与端侧
      BlueLM-GUI
      Xiaomi-GUI-0
      PhoneBuddy
      X-OmniClaw
      LiMAC
    Web 智能体
      MolmoWeb
      Fara-1.5
      Holo1
      WebGUM · AutoWebGLM
    统一与新架构
      ShowUI
      Magma · UI + 机器人
      NaviMaster · GUI + 具身
      LLaDA-UI · 扩散模型
      UI-MOPD · MintAct
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`ToolCUA`</sup> | ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents `桌面` <br> <sup><sub>*XuHao Hu, Xi Zhang, Haiyang Xu, Kyle Qiao, Jingyi Yang, Xuanjing Huang, Jing Shao, Ming Yan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.12481)\|[代码](https://github.com/X-PLUG/ToolCUA) |
| ICML<br><sup>2026</sup> | <sup>`HyperTrack`</sup> | Scaling, Benchmarking, and Reasoning of Vision-Language Agents for Mobile GUI Navigation `移动端` <sub>![HyperTrack](https://img.shields.io/badge/HyperTrack-grey)</sub> <br> <sup><sub>*Heng Qu, Yike Liu, Renren Jin, Wenzong Zhang, Pengzhi Gao, Wei Liu, Jian Luan*</sub></sup> | [论文](https://arxiv.org/abs/2605.27134)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`NaviMaster`</sup> | NaviMaster: Learning a Unified Policy for GUI and Embodied Navigation Tasks `GUI+具身` <br> <sup><sub>*Zhihao Luo, Wentao Yan, Jingyu Gong, Min Wang, Zhizhong Zhang, Xuhong Wang, Yuan Xie, Xin Tan*</sub></sup> | [论文](https://arxiv.org/abs/2508.02046)\|[项目主页](https://iron-boyy.github.io/navimaster-page/) |
| ACL<br><sup>2026</sup> | <sup>`GUI0`</sup> | GUI0: Self-Evolving Foundational GUI Agents in Super App Ecosystems `移动端` <br> <sup><sub>*Xinyi Wang, Wei Dai, Kyle Qiao, Ke Wang, Peng Chen, Gang Cao, Kang Qin, Zhongpu Wang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.2052/)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`SecAgent`</sup> | SecAgent: Efficient Mobile GUI Agent with Semantic Context `移动端` <br> <sup><sub>*Yiping Xie, Chensong, Jingxuan Xing, Wei Jiang, Zekun Zhu, Yingyao Wang, Pi Bu, Jun Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.08533)\|[数据](https://huggingface.co/datasets/alibabagroup/CMGUI) |
| ACL Findings<br><sup>2026</sup> | <sup>`OpenPhone`</sup> | OpenPhone: Mobile Agentic Foundation Models `移动端` <br> <sup><sub>*Yangqin Jiang, Chao Huang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1518/)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`MaP`</sup> | Towards Omni-dimensional GUI Agent Navigation with Masked Trajectory Prediction <br> <sup><sub>*Yan Zhang, Pei Fu, Daiqing Wu, Huawen Shen, Ruoceng Zhang, Shaojie Zhang, Jiahui Yang, Yu Zhou, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.327/)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`TickCUA`</sup> | TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters `Web` <sub>![TickCUA Boards](https://img.shields.io/badge/TickCUA_Boards-grey)</sub> <br> <sup><sub>*Sungguk Cha*</sub></sup> | [Paper](https://arxiv.org/abs/2612.44286)\|[Code](https://huggingface.co/sungguk/TickCUA-0.2M) |
| arXiv<br><sup>2026</sup> | <sup>`NorthCUA`</sup> | NorthCUA Technical Report: Turbocharging Computer-Use Agents through Experience at Scale `桌面` <br> <sup><sub>*Chaoyun Zhang, Bingxuan Li, Pinxue Guo, Yangfan Gao, Zikun Cai, Tianci Xie, Hui Li, Yuqi Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2611.02102)\|[代码](https://github.com/beipo-ai/NorthCUA) |
| arXiv<br><sup>2026</sup> | <sup>`Mage-VL-Cowork`</sup> | Mage-VL-Cowork: A Full Training Recipe to Learn Hybrid Computer Use From Evolved Harnesses `桌面` <br> <sup><sub>*Xiaoyi Zhang, Haoqing Wang, Xinjie Zhang, Xiang Ming, Xing Wang, Senqiao Yang, Kaichen Zhang, Zhaoyang Jia, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.40747)\|[项目主页](https://microsoft.github.io/Mage) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Helix`</sup> | OS-Helix: Unifying GUI Interaction and Code Execution in Native Computer-Using Agents `桌面` <br> <sup><sub>*Bowen Yang, Kaiming Jin, Zichen Ding, Zhenyu Wu, Zehao Li, Zhoumianze Liu, Kanzhi Cheng, Fangzhi Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.22234)\|[代码](https://github.com/OS-Copilot/OS-Helix) |
| arXiv<br><sup>2026</sup> | <sup>`OpenGCUA`</sup> | OpenGCUA: Toward a Fully Open Stack for Generalist Computer Use `桌面` <br> <sup><sub>*Hanzhang Zhou, Long Li, Quyu Kong, Lei Wang, Panrong Tong, Long Chen, Tianyu Xia, Gongjie Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.22200)\|[代码](https://github.com/Tongyi-MAI/OpenGCUA) |
| arXiv<br><sup>2026</sup> | <sup>`OpenMobile-2`</sup> | OpenMobile-2: Building Versatile Mobile Agents with Scalable Environments and App-Native Tools `移动端` <br> <sup><sub>*Chenyang Yan, Yingying Zhang, Kanzhi Cheng, Qiushi Sun, Zhengyuan Pan, Zheng Ma, Hang Yan, Yian Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.14157)\|[代码](https://github.com/OpenMobile2/OpenMobile2-Code) |
| arXiv<br><sup>2026</sup> | <sup>`MintAct`</sup> | MintAct: A Unified Visual Agent for Digital Environments `跨平台` <br> <sup><sub>*Mingfei Gao, Rui Tian, Haiming Gang, Bohan Zhai, Le Zhang, Yuanzheng Gong, Di Feng, Ege Özsoy, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.22083)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`LLaDA-UI`</sup> | LLaDA-UI: Bringing Block-wise Diffusion to Vision-Language GUI Agents `跨平台` <br> <sup><sub>*Zhangxuan Gu, Haoxing Chen, Qi Qin, Yi Xin, Kai Gan, Lin Liu, Long Cui, Xiaomei Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.13287)\|[代码](https://github.com/inclusionAI/LLaDA-UI) |
| arXiv<br><sup>2026</sup> | <sup>`BlueLM-GUI`</sup> | BlueLM-GUI Technical Report: A Real-Device-Centric Flywheel for Self-Improving Mobile GUI Agents `移动端` <br> <sup><sub>*Tong Ye, Kunyang Han, Guozhi Wang, Longqiang Luo, Zhifeng Ding, Yongxiang Zhang, Xiaolei Shen, Yuxuan Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.12394)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Venus-2`</sup> | UI-Venus-2 Technical Report `跨平台` <br> <sup><sub>*Venus Team, Zhuohan Cai, Haoxing Chen, Jiaxuan Chen, Weizhi Chen, Changlong Gao, Zhangxuan Gu, Yuan Guo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.00028)\|[项目主页](https://ui-venus.github.io/UI-Venus-2/) |
| arXiv<br><sup>2026</sup> | <sup>`UI-Mate`</sup> | UI-Mate: Advancing Open-Weight Foundation GUI Agents with In-Context Demonstrations `跨平台` <br> <sup><sub>*Zihan Ding, Longxu Dou, Qi Gao, Xiangwu Guo, Shengchao Hu, Zilong Huang, Zihang Jiang, Lei Ke, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.15930)\|[代码](https://github.com/Tencent/UI-Mate) |
| arXiv<br><sup>2026</sup> | <sup>`Qwen-CUA`</sup> | Qwen-CUA: Native Computer Use for (almost) Everything `跨平台` <br> <sup><sub>*Dunjie Lu, Shuai Bai, Tianyi Bai, Sicheng Fan, Chang Gao, Jian Guan, Feng Hu, Mianqiu Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.02352)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`Qwen-UI-Agent`</sup> | Qwen-UI-Agent Technical Report: Toward Next-Generation Real-World Centric Foundation GUI Agents `跨平台` <br> <sup><sub>*Hanzhang Zhou, Panrong Tong, Xu Zhang, Quyu Kong, Chenglin Cai, Tianyu Xia, Gongjie Zhang, Jianan Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.28227)\|[项目主页](https://tongyi-mai.github.io/Qwen-UI-Agent/) |
| arXiv<br><sup>2026</sup> | <sup>`EvoCUA-1.5`</sup> | EvoCUA-1.5: Online Reinforcement Learning for Multi-turn Computer-Use Agents `桌面` <br> <sup><sub>*Mianqiu Huang, Taofeng Xue, Chong Peng, Jinrui Ding, Jie Yang, Sicheng Fan, Jiale Hong, Yufei Gao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.09773)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-MOPD`</sup> | UI-MOPD: Multi-Platform On-Policy Distillation for Unified GUI Agents `跨平台` <br> <sup><sub>*Niu Lian, Tongbo Chen, Zhehao Yu, Chengzhen Duan, Fazhan Liu, Hui Liu, Pei Fu, Jian Luan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.04425)\|[代码](https://github.com/EliSpectre/UI-MOPD) |
| arXiv<br><sup>2026</sup> | <sup>`Xiaomi-GUI-0`</sup> | Xiaomi-GUI-0 Technical Report `移动端` <br> <sup><sub>*Wanxia Cao, Chengzhen Duan, Pei Fu, Pengzhi Gao, Niu Lian, Fazhan Liu, Hui Liu, Heng Qu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.31410)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`PhoneBuddy`</sup> | PhoneBuddy: Training Open Models for Agentic Phone Use `移动端` <br> <sup><sub>*Zhengyang Tang, Xin Lai, Pengyuan Lyu, Xinyuan Wang, Tianyi Bai, Chenxin Li, Yiduo Guo, Huawen Shen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.23049)\|[代码](https://github.com/PhoneBuddyAI/phonebuddy) |
| arXiv<br><sup>2026</sup> | <sup>`Fara-1.5`</sup> | Fara-1.5: Scalable Learning Environments for Computer Use Agents `Web` <br> <sup><sub>*Ahmed Awadallah, Sahil Gupta, Yash Lara, Yadong Lu, Hussein Mozannar, Akshay Nambi, Zach Nussbaum, Yash Pandya, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.20785)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`X-OmniClaw`</sup> | X-OmniClaw Technical Report: A Unified Mobile Agent for Multimodal Understanding and Interaction `移动端` <br> <sup><sub>*Xiaoming Ren, Ru Zhen, Chao Li, Yang Song, Qiuxia Hou, Yanhao Zhang, Peng Liu, Qi Qi, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.05765)\|[代码](https://github.com/OPPO-Mente-Lab/X-OmniClaw) |
| arXiv<br><sup>2026</sup> | <sup>`MolmoWeb`</sup> | MolmoWeb: Open Visual Web Agent and Open Data for the Open Web `Web` <br> <sup><sub>*Tanmay Gupta, Piper Wolters, Zixian Ma, Peter Sushko, Rock Yuren Pang, Diego Llanes, Yue Yang, Taira Anderson, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.08516)\|[项目主页](https://allenai.org/blog/molmoweb) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Libra`</sup> | GUI-Libra: Training Native GUI Agents to Reason and Act with Action-aware Supervision and Partially Verifiable RL `跨平台` <br> <sup><sub>*Rui Yang, Qianhui Wu, Zhaoyang Wang, Hanyang Chen, Ke Yang, Hao Cheng, Huaxiu Yao, Baolin Peng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.22190)\|[代码](https://github.com/GUI-Libra/GUI-Libra) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Owl-1.5`</sup> | Mobile-Agent-v3.5: Multi-platform Fundamental GUI Agents `跨平台` <br> <sup><sub>*Haiyang Xu, Xi Zhang, Haowei Liu, Junyang Wang, Zhaozai Zhu, Shengjie Zhou, Xuhao Hu, Feiyu Gao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.16855)\|[代码](https://github.com/X-PLUG/MobileAgent/tree/main/Mobile-Agent-v3.5) |
| arXiv<br><sup>2026</sup> | <sup>`UI-Venus-1.5`</sup> | UI-Venus-1.5 Technical Report `跨平台` <br> <sup><sub>*Venus Team, Changlong Gao, Zhangxuan Gu, Yulin Liu, Xinyu Qiu, Shuheng Shen, Yue Wen, Tianyu Xia, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.09082)\|[代码](https://github.com/inclusionAI/UI-Venus) |
| arXiv<br><sup>2026</sup> | <sup>`OmegaUse`</sup> | OmegaUse: Building a General-Purpose GUI Agent for Autonomous Task Execution `跨平台` <br> <sup><sub>*Le Zhang, Yixiong Xiao, Xinjiang Lu, Jingjia Cao, Yusai Zhao, Jingbo Zhou, Lang An, Zikan Feng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.20380)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`EvoCUA`</sup> | EvoCUA: Evolving Computer Use Agents via Learning from Scalable Synthetic Experience `桌面` <br> <sup><sub>*Taofeng Xue, Chong Peng, Mianqiu Huang, Linsen Guo, Tiancheng Han, Haozhe Wang, Jianing Wang, Xiaocheng Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.15876)\|[代码](https://github.com/meituan/EvoCUA) |

</details>

<details>
<summary><h3>2025</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`OpenCUA`</sup> | OpenCUA: Open Foundations for Computer-Use Agents `桌面` <sub>![AgentNet](https://img.shields.io/badge/AgentNet-grey)</sub> <br> <sup><sub>*Xinyuan Wang, Bowen Wang, Dunjie Lu, Junlin Yang, Tianbao Xie, Junli Wang, Jiaqi Deng, Xiaole Guo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.09123)\|[代码](https://github.com/xlang-ai/OpenCUA) |
| ICML<br><sup>2025</sup> | <sup>`Aguvis`</sup> | Aguvis: Unified Pure Vision Agents for Autonomous GUI Interaction `跨平台` <br> <sup><sub>*Yiheng Xu, Zekun Wang, Junli Wang, Dunjie Lu, Tianbao Xie, Amrita Saha, Doyen Sahoo, Tao Yu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.04454)\|[代码](https://github.com/xlang-ai/aguvis) |
| ICLR<br><sup>2025</sup> | <sup>`LiMAC`</sup> | Lightweight Neural App Control `移动端` <br> <sup><sub>*Filippos Christianos, Georgios Papoudakis, Thomas Coste, Jianye Hao, Jun Wang, Kun Shao*</sub></sup> | [论文](https://arxiv.org/abs/2410.17883)\|代码 |
| CVPR<br><sup>2025</sup> | <sup>`SpiritSight`</sup> | SpiritSight Agent: Advanced GUI Agent with One Look `跨平台` <br> <sup><sub>*Zhiyuan Huang, Ziming Cheng, Junting Pan, Zhaohui Hou, Mingjie Zhan*</sub></sup> | [论文](https://arxiv.org/abs/2503.03196)\|[项目主页](https://hzhiyuan.github.io/SpiritSight-Agent) |
| CVPR<br><sup>2025</sup> | <sup>`Magma`</sup> | Magma: A Foundation Model for Multimodal AI Agents `UI+机器人` <br> <sup><sub>*Jianwei Yang, Reuben Tan, Qianhui Wu, Ruijie Zheng, Baolin Peng, Yongyuan Liang, Yu Gu, Mu Cai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2502.13130)\|[代码](https://github.com/microsoft/Magma) |
| CVPR<br><sup>2025</sup> | <sup>`ShowUI`</sup> | ShowUI: One Vision-Language-Action Model for GUI Visual Agent `跨平台` <br> <sup><sub>*Kevin Qinghong Lin, Linjie Li, Difei Gao, Zhengyuan Yang, Shiwei Wu, Zechen Bai, Weixian Lei, Lijuan Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.17465)\|[代码](https://github.com/showlab/ShowUI) |
| arXiv<br><sup>2025</sup> | <sup>`ScaleCUA`</sup> | ScaleCUA: Scaling Open-Source Computer Use Agents with Cross-Platform Data `跨平台` <br> <sup><sub>*Zhaoyang Liu, Jingjing Xie, Zichen Ding, Zehao Li, Bowen Yang, Zhenyu Wu, Xuehui Wang, Qiushi Sun, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.15221)\|[代码](https://github.com/OpenGVLab/ScaleCUA) |
| arXiv<br><sup>2025</sup> | <sup>`UI-TARS-2`</sup> | UI-TARS-2 Technical Report: Advancing GUI Agent with Multi-Turn Reinforcement Learning `跨平台` <br> <sup><sub>*Haoming Wang, Haoyang Zou, Huatong Song, Jiazhan Feng, Junjie Fang, Junting Lu, Longxiang Liu, Qinyu Luo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.02544)\|[代码](https://github.com/bytedance/UI-TARS) |
| arXiv<br><sup>2025</sup> | <sup>`GUI-Owl`</sup> | Mobile-Agent-v3: Fundamental Agents for GUI Automation `跨平台` <br> <sup><sub>*Jiabo Ye, Xi Zhang, Haiyang Xu, Haowei Liu, Junyang Wang, Zhaoqing Zhu, Ziwei Zheng, Feiyu Gao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.15144)\|[代码](https://github.com/X-PLUG/MobileAgent) |
| arXiv<br><sup>2025</sup> | <sup>`UI-Venus`</sup> | UI-Venus Technical Report: Building High-performance UI Agents with RFT `移动端` <br> <sup><sub>*Zhangxuan Gu, Zhengwen Zeng, Zhenyu Xu, Xingran Zhou, Shuheng Shen, Yunfei Liu, Beitong Zhou, Changhua Meng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.10833)\|[代码](https://github.com/inclusionAI/UI-Venus) |
| arXiv<br><sup>2025</sup> | <sup>`Holo1`</sup> | Surfer-H Meets Holo1: Cost-Efficient Web Agent Powered by Open Weights `Web` <br> <sup><sub>*Mathieu Andreux, Breno Baldas Skuk, Hamza Benchekroun, Emilien Biré, Antoine Bonnet, Riaz Bordie, Nathan Bout, Matthias Brunel, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.02865)\|代码 |
| arXiv<br><sup>2025</sup> | <sup>`UI-TARS`</sup> | UI-TARS: Pioneering Automated GUI Interaction with Native Agents `跨平台` <br> <sup><sub>*Yujia Qin, Yining Ye, Junjie Fang, Haoming Wang, Shihao Liang, Shizuo Tian, Junda Zhang, Jiahao Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2501.12326)\|[代码](https://github.com/bytedance/UI-TARS) |
| arXiv<br><sup>2025</sup> | <sup>`InfiGUIAgent`</sup> | InfiGUIAgent: A Multimodal Generalist GUI Agent with Native Reasoning and Reflection `跨平台` <br> <sup><sub>*Yuhang Liu, Pengxiang Li, Zishu Wei, Congkai Xie, Xueyu Hu, Xinchen Xu, Shengyu Zhang, Xiaotian Han, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2501.04575)\|[代码](https://github.com/Reallm-Labs/InfiGUIAgent) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2024</sup> | <sup>`WebAgent`</sup> | A Real-World WebAgent with Planning, Long Context Understanding, and Program Synthesis `Web` <br> <sup><sub>*Izzeddin Gur, Hiroki Furuta, Austin Huang, Mustafa Safdari, Yutaka Matsuo, Douglas Eck, Aleksandra Faust*</sub></sup> | [论文](https://arxiv.org/abs/2307.12856)\|代码 |
| ICLR<br><sup>2024</sup> | <sup>`WebGUM`</sup> | Multimodal Web Navigation with Instruction-Finetuned Foundation Models `Web` <br> <sup><sub>*Hiroki Furuta, Kuang-Huei Lee, Ofir Nachum, Yutaka Matsuo, Aleksandra Faust, Shixiang Shane Gu, Izzeddin Gur*</sub></sup> | [论文](https://arxiv.org/abs/2305.11854)\|代码 |
| CVPR<br><sup>2024</sup> | <sup>`CogAgent`</sup> | CogAgent: A Visual Language Model for GUI Agents `跨平台` <br> <sup><sub>*Wenyi Hong, Weihan Wang, Qingsong Lv, Jiazheng Xu, Wenmeng Yu, Junhui Ji, Yan Wang, Zihan Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2312.08914)\|[代码](https://github.com/THUDM/CogAgent) |
| ACL<br><sup>2024</sup> | <sup>`CoCo-Agent`</sup> | CoCo-Agent: A Comprehensive Cognitive MLLM Agent for Smartphone GUI Automation `移动端` <br> <sup><sub>*Xinbei Ma, Zhuosheng Zhang, Hai Zhao*</sub></sup> | [论文](https://arxiv.org/abs/2402.11941)\|[代码](https://github.com/xbmxb/CoCo-Agent) |
| ACL Findings<br><sup>2024</sup> | <sup>`Auto-GUI`</sup> | You Only Look at Screens: Multimodal Chain-of-Action Agents `移动端` <br> <sup><sub>*Zhuosheng Zhang, Aston Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2309.11436)\|[代码](https://github.com/cooelf/Auto-GUI) |
| KDD<br><sup>2024</sup> | <sup>`AutoWebGLM`</sup> | AutoWebGLM: A Large Language Model-based Web Navigating Agent `Web` <br> <sup><sub>*Hanyu Lai, Xiao Liu, Iat Long Iong, Shuntian Yao, Yuxuan Chen, Pengbo Shen, Hao Yu, Hanchen Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2404.03648)\|[代码](https://github.com/THUDM/AutoWebGLM) |
| arXiv<br><sup>2024</sup> | <sup>`Falcon-UI`</sup> | Falcon-UI: Understanding GUI Before Following User Instructions `跨平台` <br> <sup><sub>*Huawen Shen, Chang Liu, Gengluo Li, Xinlong Wang, Yu Zhou, Can Ma, Xiangyang Ji*</sub></sup> | [论文](https://arxiv.org/abs/2412.09362)\|代码 |
| arXiv<br><sup>2024</sup> | <sup>`AutoGLM`</sup> | AutoGLM: Autonomous Foundation Agents for GUIs `Web/移动端` <br> <sup><sub>*Xiao Liu, Bo Qin, Dongzhu Liang, Guang Dong, Hanyu Lai, Hanchen Zhang, Hanlin Zhao, Iat Long Iong, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.00820)\|代码 |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="gui-grounding">🎯 GUI 定位与屏幕理解</h2></summary>

> 根据自然语言指令定位 UI 元素，以及屏幕解析与 UI 理解。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((GUI 定位))
    定位模型与数据
      SeeClick
      OS-Atlas
      UGround
      Aria-UI
      Jedi
      GroundCUA
    超越坐标 token
      GUI-Actor
      Seg2Click
      ScreenParse
      视觉-语言扩散定位
    缩放与视觉搜索
      UI-Zoomer
      InnerZoom
      GUI-Lens
      RegionFocus
      V2P · GUI-Eyes
    RL 与测试时扩展
      GTA1
      InfiGUI-G1
      GUI-Cursor
      Propose-then-Critic
      LPO
    可靠性与校准
      SafeGround
      PACE
      BAMI
    屏幕解析与理解
      OmniParser
      Ferret-UI · Ferret-UI 2
      ScreenAI
      Pix2Struct
      SoM
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`GUI-SD`</sup> | Learn Where to Click from Yourself: On-Policy Self-Distillation for GUI Grounding <br> <sup><sub>*Yan Zhang, Daiqing Wu, Huawen Shen, Can Ma, Yu Zhou*</sub></sup> | [论文](https://arxiv.org/abs/2605.00642)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`PAGER`</sup> | PAGER: Bridging the Semantic-Execution Gap in Point-Precise Geometric GUI Control <sub>![PAGE Bench](https://img.shields.io/badge/PAGE_Bench-grey)</sub> <br> <sup><sub>*Jingxuan Wei, Xi Bai, Shan Liu, Caijun Jia, Zheng Sun, Xinglong Xu, Siyuan Li, Linzhuang Sun, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.15963)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`ScreenParse`</sup> | ScreenParse: Moving Beyond Sparse Grounding with Complete Screen Parsing Supervision <sub>![ScreenParse](https://img.shields.io/badge/ScreenParse-grey)</sub> <br> <sup><sub>*A. Said Gurbuz, Sunghwan Hong, Ahmed Nassar, Marc Pollefeys, Peter Staar*</sub></sup> | [论文](https://arxiv.org/abs/2602.14276)\|[项目主页](https://saidgurbuz.github.io/screenparse/) |
| ICML<br><sup>2026</sup> | <sup>`GUI-Cursor`</sup> | Learning GUI Grounding with Spatial Reasoning from Visual Feedback <br> <sup><sub>*Yu Zhao, Wei-Ning Chen, Huseyin Atahan Inan, Samuel Kessler, Lu Wang, Lukas Wutschitz, Fangkai Yang, Chaoyun Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.21552)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`Trifuse`</sup> | Trifuse: Enhancing Attention-Based GUI Grounding via Multimodal Fusion <br> <sup><sub>*Longhui Ma, Di Zhao, Siwei Wang, Zhao Lv, Miao Wang*</sub></sup> | [论文](https://arxiv.org/abs/2602.06351)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`GUI-Spotlight`</sup> | GUI-Spotlight: Adaptive Iterative Focus Refinement for Enhanced GUI Visual Grounding <br> <sup><sub>*Bin Lei, Nuo Xu, Ali Payani, Mingyi Hong, Chunhua Liao, Yu Cao, Caiwen Ding*</sub></sup> | [论文](https://arxiv.org/abs/2510.04039)\|代码 |
| ICLR<br><sup>2026</sup> | <sup>`GroundCUA`</sup> | Grounding Computer Use Agents on Human Demonstrations `桌面` <sub>![GroundCUA](https://img.shields.io/badge/GroundCUA-grey)</sub> <br> <sup><sub>*Aarash Feizi, Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Kaixin Li, Rabiul Awal, Xing Han Lù, Johan Obando-Ceron, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2511.07332)\|[代码](https://github.com/ServiceNow/GroundCUA) |
| ICLR<br><sup>2026</sup> | <sup>`GTA1`</sup> | GTA1: GUI Test-time Scaling Agent `跨平台` <br> <sup><sub>*Yan Yang, Dongxu Li, Yutong Dai, Yuhao Yang, Ziyang Luo, Zirui Zhao, Zhiyuan Hu, Junzhe Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.05791)\|[代码](https://github.com/Yan98/GTA1) |
| CVPR<br><sup>2026</sup> | <sup>`BAMI`</sup> | BAMI: Training-Free Bias Mitigation in GUI Grounding <br> <sup><sub>*Borui Zhang, Bo Zhang, Bo Wang, Wenzhao Zheng, Yuhao Cheng, Liang Tang, Yiqiang Yan, Jie Zhou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.06664)\|[代码](https://github.com/Neur-IO/BAMI) |
| CVPR<br><sup>2026</sup> | <sup>`--`</sup> | Towards GUI Agents: Vision-Language Diffusion Models for GUI Grounding <br> <sup><sub>*Shrinidhi Kumbhar, Haofu Liao, Srikar Appalaraju, Kunwar Yashraj Singh*</sub></sup> | [论文](https://arxiv.org/abs/2603.26211)\|代码 |
| ECCV<br><sup>2026</sup> | <sup>`GUI-AIMA`</sup> | GUI-AIMA: Aligning Intrinsic Multimodal Attention with a Context Anchor for GUI Grounding <br> <sup><sub>*Shijie Zhou, Viet Lai, Hao Tan, Jihyung Kil, Wanrong Zhu, Changyou Chen, Ruiyi Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2511.00810)\|[代码](https://github.com/sjz5202/GUI-AIMA) |
| ECCV<br><sup>2026</sup> | <sup>`DeCoPatch`</sup> | DeCoPatch: Revealing Causal Latent Subspaces in Vision-Language Models for GUI Grounding <br> <sup><sub>*Yongkang Zhang, Linjia Kang, Zhimin Wang, Duo Wu, Zhi Wang*</sub></sup> | [论文](https://eccv.ecva.net/virtual/2026/poster/4189)\|代码 |
| ECCV<br><sup>2026</sup> | <sup>`CANL`</sup> | Learning from Reliable Negatives: Confidence-Anchored Test-Time Adaptation for GUI Grounding <br> <sup><sub>*Yizhou Liu, Fei Tang, Yuchen Yan, Zhengxi Lu, Songqin Nong, Tao Jiang, Wenhao Xu, Wenqi Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.15307)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`PACE`</sup> | How Many Pixels Is a Digit Worth? Place-Aware Coordinate Entropy for GUI Agent Confidence Estimation <br> <sup><sub>*Yunxiang Li, Xixin Wu, Helen Meng*</sub></sup> | [论文](https://arxiv.org/abs/2609.24277)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`InfiGUI-G1`</sup> | InfiGUI-G1: Advancing GUI Grounding with Adaptive Exploration Policy Optimization <br> <sup><sub>*Yuhang Liu, Zeyu Liu, Shuanghe Zhu, Pengxiang Li, Congkai Xie, Jiasheng Wang, Xavier Hu, Xiaotian Han, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.05731)\|[代码](https://github.com/InfiXAI/InfiGUI-G1) |
| IJCAI<br><sup>2026</sup> | <sup>`--`</sup> | Focus Like a Human: Efficient GUI Grounding via Coarse-to-Fine Visual Attention and Parallel Verification <br> <sup><sub>*Zhenhua Yang, Xiachong Feng, Weihong Zhong, Lunjun Liu, Xiaocheng Feng, Bing Qin*</sub></sup> | [论文](https://www.ijcai.org/proceedings/2026/49)\|代码 |
| COLM<br><sup>2026</sup> | <sup>`--`</sup> | Improving GUI Grounding with Explicit Position-to-Coordinate Mapping <br> <sup><sub>*Suyuchen Wang, Tianyu Zhang, Ahmed Masry, Christopher Pal, Spandana Gella, Bang Liu, Perouz Taslakian*</sub></sup> | [论文](https://arxiv.org/abs/2510.03230)\|代码 |
| ACM MM<br><sup>2026</sup> | <sup>`RankGround`</sup> | RankGround: Efficient High-Resolution GUI Grounding via Lightweight Reranker-Guided Crop Selection <br> <sup><sub>*Liyang Fan, Xinping Bi, Yitai Li, Shuaimin Li, Hui Li, Min Yang*</sub></sup> | [论文](https://arxiv.org/abs/2609.18690)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`LPO`</sup> | LPO: Towards Accurate GUI Agent Interaction via Location Preference Optimization <br> <sup><sub>*Jiaqi Tang, Yu Xia, Yi-Feng Wu, Yuwei Hu, Yuhui Chen, Qing-Guo Chen, Xiaogang Xu, Xiangyu Wu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.09373)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | Lexical Coupling in GUI Element Grounding: Sentence Embeddings Track Labels across Mobile and Web `Web/移动端` <br> <sup><sub>*Qijia Chen, Giulio Jacucci*</sub></sup> | [论文](https://arxiv.org/abs/2608.21794)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`BiGrounder`</sup> | BiGrounder: Bidirectional Training Unlocks the Potential of GUI Grounding <br> <sup><sub>*Dengyao Shi, Tianyu Fu, Fei Hu, Anyang Su, Hanning Wang, Shuo Wang, Minghui Wu, Chenxu Zhao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2611.07765)\|[代码](https://github.com/Spell-shi/BiGrounder) |
| arXiv<br><sup>2026</sup> | <sup>`GroundGUI`</sup> | GroundGUI: GUI Grounding by High-Quality Data and Distillation-to-Reinforcement Learning <br> <sup><sub>*Qingsong Xie, Jiahao Tian, Jiacheng Tang, Zhifeng Li, Madalina Ciobanu, Navan Preet Singh, Qingqing Mao, Ritankar Das*</sub></sup> | [论文](https://arxiv.org/abs/2610.19100)\|[代码](https://github.com/PrentisAI/GroundGUI) |
| arXiv<br><sup>2026</sup> | <sup>`Seg2Click`</sup> | Seg2Click: Learning Pixel-Level Action Masks for GUI Visual Grounding <br> <sup><sub>*Jingchao Wang, Dingjiang Huang*</sub></sup> | [论文](https://arxiv.org/abs/2610.16234)\|[代码](https://github.com/jcwang0602/Seg2Click) |
| arXiv<br><sup>2026</sup> | <sup>`ConClick`</sup> | ConClick: Element-Wise Contrastive Learning Improves GUI Grounding <br> <sup><sub>*Ruotian Zhang, Yuhui Zhang, Junzhe Huang, Yu Xin, Hehe Fan, Xiaoxiao Sun*</sub></sup> | [论文](https://arxiv.org/abs/2610.13268)\|[代码](https://github.com/zhangruotian/ConClick) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Lens`</sup> | GUI-Lens: Enabling Precise GUI Grounding for Off-the-Shelf VLMs via Coarse-to-Fine Cropping <br> <sup><sub>*Zichuan Fu, Shirong Wang, Wenlin Zhang, Guojing Li, Yimin Deng, Jingtong Gao, Junjia Qi, Hanyu Yan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.03270)\|[代码](https://github.com/wangshirong123/GUI-Lens) |
| arXiv<br><sup>2026</sup> | <sup>`InnerZoom`</sup> | One Forward Beats Two: InnerZoom for Accurate and Efficient GUI Grounding <br> <sup><sub>*Chen Liu, Ling Chen, Hanzhang Zhou, Liangyu Chen, Chenglin Cai, Xin Yu, Steven Hoi, Yue Wang*</sub></sup> | [论文](https://arxiv.org/abs/2606.30084)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`GoClick`</sup> | GoClick: Lightweight Element Grounding Model for Autonomous GUI Interaction <br> <sup><sub>*Hongxin Li, Yuntao Chen, Zhaoxiang Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2604.23941)\|[代码](https://github.com/ZJULiHongxin/GoClick) |
| arXiv<br><sup>2026</sup> | <sup>`Propose-then-Critic`</sup> | Measure Twice, Click Once: Co-evolving Proposer and Visual Critic via Reinforcement Learning for GUI Grounding <br> <sup><sub>*Wenkai Wang, Xiyun Li, Hongcan Guo, Wenhao Yu, Tianqing Fang, Haitao Mi, Dong Yu, Shengyu Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2604.21268)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Zoomer`</sup> | UI-Zoomer: Uncertainty-Driven Adaptive Zoom-In for GUI Grounding <br> <sup><sub>*Fei Tang, Bofan Chen, Zhengxi Lu, Tongbo Chen, Songqin Nong, Tao Jiang, Wenhao Xu, Weiming Lu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.14113)\|[代码](https://github.com/ZJU-REAL/UI-Zoomer) |
| arXiv<br><sup>2026</sup> | <sup>`POINTS-GUI-G`</sup> | POINTS-GUI-G: GUI-Grounding Journey <br> <sup><sub>*Zhongyin Zhao, Yuan Liu, Yikun Liu, Haicheng Wang, Le Tian, Xiao Zhou, Yangxiu You, Zilin Yu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.06391)\|[代码](https://github.com/Tencent/POINTS-GUI) |
| arXiv<br><sup>2026</sup> | <sup>`SafeGround`</sup> | SafeGround: Know When to Trust GUI Grounding Models via Uncertainty Calibration <br> <sup><sub>*Qingni Wang, Yue Fan, Xin Eric Wang*</sub></sup> | [论文](https://arxiv.org/abs/2602.02419)\|[代码](https://github.com/UCSB-AI/SAFEGROUND) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-Eyes`</sup> | GUI-Eyes: Tool-Augmented Perception for Visual Grounding in GUI Agents <br> <sup><sub>*Chen Chen, Jiawei Shao, Dakuan Lu, Haoyi Hu, Xiangcheng Liu, Hantao Yao, Wu Liu*</sub></sup> | [论文](https://arxiv.org/abs/2601.09770)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`V2P`</sup> | V2P: Visual Attention Calibration for GUI Grounding via Background Suppression and Center Peaking <br> <sup><sub>*Jikai Chen, Long Chen, Dong Wang, Qinglin Su, Zhixuan Chu, Bingguang Hao, Leilei Gan, Chenyi Zhuang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.06899)\|代码 |

</details>

<details>
<summary><h3>2025</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`GUI-Actor`</sup> | GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents `跨平台` <br> <sup><sub>*Qianhui Wu, Kanzhi Cheng, Rui Yang, Chaoyun Zhang, Jianwei Yang, Huiqiang Jiang, Jian Mu, Baolin Peng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.03143)\|[代码](https://github.com/microsoft/GUI-Actor) |
| NeurIPS<br><sup>2025</sup> | <sup>`Jedi`</sup> | Scaling Computer-Use Grounding via User Interface Decomposition and Synthesis `桌面` <sub>![OSWorld-G](https://img.shields.io/badge/OSWorld--G-grey)</sub> <br> <sup><sub>*Tianbao Xie, Jiaqi Deng, Xiaochuan Li, Junlin Yang, Haoyuan Wu, Jixuan Chen, Wenjing Hu, Xinyuan Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2505.13227)\|[代码](https://github.com/xlang-ai/OSWorld-G) |
| ICLR<br><sup>2025</sup> | <sup>`OS-Atlas`</sup> | OS-ATLAS: A Foundation Action Model for Generalist GUI Agents `跨平台` <sub>![ScreenSpot-v2](https://img.shields.io/badge/ScreenSpot--v2-grey)</sub> <br> <sup><sub>*Zhiyong Wu, Zhenyu Wu, Fangzhi Xu, Yian Wang, Qiushi Sun, Chengyou Jia, Kanzhi Cheng, Zichen Ding, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.23218)\|[代码](https://github.com/OS-Copilot/OS-Atlas) |
| ICLR<br><sup>2025</sup> | <sup>`Ferret-UI 2`</sup> | Ferret-UI 2: Mastering Universal User Interface Understanding Across Platforms `跨平台` <br> <sup><sub>*Zhangheng Li, Keen You, Haotian Zhang, Di Feng, Harsh Agrawal, Xiujun Li, Mohana Prasad Sathya Moorthy, Jeff Nichols, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.18967)\|代码 |
| ICLR<br><sup>2025</sup> | <sup>`UGround`</sup> | Navigating the Digital World as Humans Do: Universal Visual Grounding for GUI Agents `跨平台` <br> <sup><sub>*Boyu Gou, Ruohan Wang, Boyuan Zheng, Yanan Xie, Cheng Chang, Yiheng Shu, Huan Sun, Yu Su*</sub></sup> | [论文](https://arxiv.org/abs/2410.05243)\|[代码](https://github.com/OSU-NLP-Group/UGround) |
| ICCV<br><sup>2025</sup> | <sup>`RegionFocus`</sup> | Visual Test-time Scaling for GUI Agent Grounding `跨平台` <br> <sup><sub>*Tiange Luo, Lajanugen Logeswaran, Justin Johnson, Honglak Lee*</sub></sup> | [论文](https://arxiv.org/abs/2505.00684)\|[代码](https://github.com/tiangeluo/RegionFocus) |
| ACL Findings<br><sup>2025</sup> | <sup>`Aria-UI`</sup> | Aria-UI: Visual Grounding for GUI Instructions `跨平台` <br> <sup><sub>*Yuhao Yang, Yue Wang, Dongxu Li, Ziyang Luo, Bei Chen, Chao Huang, Junnan Li*</sub></sup> | [论文](https://arxiv.org/abs/2412.16256)\|[代码](https://github.com/AriaUI/Aria-UI) |
| arXiv<br><sup>2025</sup> | <sup>`Phi-Ground`</sup> | Phi-Ground Tech Report: Advancing Perception in GUI Grounding `跨平台` <br> <sup><sub>*Miaosen Zhang, Ziqiang Xu, Jialiang Zhu, Qi Dai, Kai Qiu, Yifan Yang, Chong Luo, Tianyi Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.23779)\|[代码](https://github.com/zhangmiaosen2000/Phi-Ground) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ECCV<br><sup>2024</sup> | <sup>`Ferret-UI`</sup> | Ferret-UI: Grounded Mobile UI Understanding with Multimodal LLMs `移动端` <br> <sup><sub>*Keen You, Haotian Zhang, Eldon Schoop, Floris Weers, Amanda Swearngin, Jeffrey Nichols, Yinfei Yang, Zhe Gan*</sub></sup> | [论文](https://arxiv.org/abs/2404.05719)\|[代码](https://github.com/apple/ml-ferret) |
| ACL<br><sup>2024</sup> | <sup>`SeeClick`</sup> | SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents `跨平台` <sub>![ScreenSpot](https://img.shields.io/badge/ScreenSpot-grey)</sub> <br> <sup><sub>*Kanzhi Cheng, Qiushi Sun, Yougang Chu, Fangzhi Xu, Yantao Li, Jianbing Zhang, Zhiyong Wu*</sub></sup> | [论文](https://arxiv.org/abs/2401.10935)\|[代码](https://github.com/njucckevin/SeeClick) |
| IJCAI<br><sup>2024</sup> | <sup>`ScreenAI`</sup> | ScreenAI: A Vision-Language Model for UI and Infographics Understanding <br> <sup><sub>*Gilles Baechler, Srinivas Sunkara, Maria Wang, Fedir Zubach, Hassan Mansoor, Vincent Etter, Victor Cărbune, Jason Lin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2402.04615)\|[数据](https://github.com/google-research-datasets/screen_annotation) |
| arXiv<br><sup>2024</sup> | <sup>`Ponder & Press`</sup> | Ponder & Press: Advancing Visual GUI Agent towards General Computer Control `跨平台` <br> <sup><sub>*Yiqin Wang, Haoji Zhang, Jingqi Tian, Yansong Tang*</sub></sup> | [论文](https://arxiv.org/abs/2412.01268)\|[项目主页](https://invinciblewyq.github.io/ponder-press-page/) |
| arXiv<br><sup>2024</sup> | <sup>`OmniParser`</sup> | OmniParser for Pure Vision Based GUI Agent `跨平台` <br> <sup><sub>*Yadong Lu, Jianwei Yang, Yelong Shen, Ahmed Awadallah*</sub></sup> | [论文](https://arxiv.org/abs/2408.00203)\|[代码](https://github.com/microsoft/OmniParser) |

</details>

<details>
<summary><h3>2023 及更早</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2023</sup> | <sup>`Pix2Struct`</sup> | Pix2Struct: Screenshot Parsing as Pretraining for Visual Language Understanding <br> <sup><sub>*Kenton Lee, Mandar Joshi, Iulia Turc, Hexiang Hu, Fangyu Liu, Julian Eisenschlos, Urvashi Khandelwal, Peter Shaw, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2210.03347)\|[代码](https://github.com/google-research/pix2struct) |
| ICLR<br><sup>2023</sup> | <sup>`Spotlight`</sup> | Spotlight: Mobile UI Understanding using Vision-Language Models with a Focus `移动端` <br> <sup><sub>*Gang Li, Yang Li*</sub></sup> | [论文](https://arxiv.org/abs/2209.14927)\|代码 |
| arXiv<br><sup>2023</sup> | <sup>`SoM`</sup> | Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V <br> <sup><sub>*Jianwei Yang, Hao Zhang, Feng Li, Xueyan Zou, Chunyuan Li, Jianfeng Gao*</sub></sup> | [论文](https://arxiv.org/abs/2310.11441)\|[代码](https://github.com/microsoft/SoM) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="agent-frameworks">🧩 智能体框架</h2></summary>

> 基于（多模态）大模型构建的提示式、模块化与多智能体系统，包括记忆与自我改进。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((智能体框架))
    多智能体系统
      Mobile-Agent-v2 · Mobile-Agent-E
      Agent S · S2 · S3
      OS-Symphony
      JarvisGUI
      mobile-use
    规划与验证
      Co-EPG
      VeriGUI
      V-Droid
      VLAA-GUI
      HAR
    记忆与技能
      AWM
      SE-GA
      EchoTrail-GUI
      CUA-Skill · WebXSkill
      SCAFFOLD · SCOPE
    GUI + 代码与工具混合
      CoAct-1
      HybridCUA
      AppAgent-Claw
      UFO²
      Terminal Agents
    探索与经验
      AppAgent · AppAgent v2
      AutoDroid · AutoDroid-V2
      PEEU
      ExpSeek
      Learning from Failure
    效率
      Prune4Web
      FocusAgent
      ST-Lite
      JIT-Planner
      EcoAgent
    经典智能体
      SeeAct
      Agent-E
      Cradle
      OS-Copilot
      UFO
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`SCOPE`</sup> | From Local Skills to Long-Horizon Web Tasks: Progressive Skill Exploration for LLM Web Agents `Web` <br> <sup><sub>*Xueyang Feng, Xiaohe Bo, Xu Chen, Quanyu Dai, Feng Wen*</sub></sup> | [论文](https://arxiv.org/abs/2611.03116)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`WebNavigator`</sup> | WebNavigator: Global Web Navigation via Interaction Graph Retrieval `Web` <br> <sup><sub>*Xuanwang Zhang, Yuteng Han, Jinnan Qi, Xinyu Liu, Kunze Meng, Mulong Xie, Zhen Wu, Xinyu Dai*</sub></sup> | [论文](https://arxiv.org/abs/2603.20366)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`NesyProAct`</sup> | NesyProAct: Proactive Neural-Symbolic Control for Web Agents `Web` <br> <sup><sub>*Tianyi Tang, Keyi Xiang, Jie-Jing Shao, Yueming Lyu, Ivor Tsang, Yew Soon Ong, Haiyan Yin*</sub></sup> | [论文](https://openreview.net/forum?id=tPE2kMl83k)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`EFR`</sup> | Reflection with Action-Induced Visual Differences for Desktop GUI Agents `桌面` <br> <sup><sub>*Yijie Ma, Chaoyue Niu, Fan Wu, Guihai Chen*</sub></sup> | [论文](https://arxiv.org/abs/2608.24015)\|[代码](https://github.com/JXMYJ/EFR) |
| NeurIPS<br><sup>2026</sup> | <sup>`CI4A`</sup> | CI4A: Semantic Component Interfaces for Agents Empowering Web Automation `Web` <br> <sup><sub>*Zhi Qiu, Jiazheng Sun, Chenxiao Xia, Jun Zheng, Xin Peng*</sub></sup> | [论文](https://arxiv.org/abs/2601.14790)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`SeaPilot`</sup> | SeaPilot: Mobile Agent with Self-refining Environment Alignment `移动端` <br> <sup><sub>*Zhigang Zuo, Senyao Li, Yufeng Jiang, Haozhao Wang, Yichen Li, Wenchao Xu, Jingcai Guo, Ruixuan Li*</sub></sup> | [论文](https://openreview.net/forum?id=YWAfNSzOLA)\|[代码](https://github.com/zuoyerumeng/SeaPilot) |
| NeurIPS<br><sup>2026</sup> | <sup>`DiagEval`</sup> | DiagEval: Trajectory-Conditioned Diagnosis for Reliable Software Evaluation with GUI Agents `桌面` <br> <sup><sub>*Sirui Hong, Liuzhijie, Tengfei Li, Wei Tao, Yifan Wu, Chenglin Wu*</sub></sup> | [论文](https://arxiv.org/abs/2605.17439)\|[代码](https://github.com/scutGit/DiagEval) |
| NeurIPS<br><sup>2026</sup> | <sup>`SkillMigrator`</sup> | Beyond Domains: Reusing Web Skills via Transferable Interaction Patterns `Web` <br> <sup><sub>*Shiqi He, Yue Cui, Feijie Wu, Xinyu Ma, Jiaheng Lu, Yaliang Li, Bolin Ding, Mosharaf Chowdhury*</sub></sup> | [论文](https://arxiv.org/abs/2606.17645)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`JIT-Planner`</sup> | Agent JIT Compilation for Latency-Optimizing Web Agent Planning and Scheduling `Web` <br> <sup><sub>*Caleb Winston, Ron Yifeng Wang, Azalia Mirhoseini, Christos Kozyrakis*</sub></sup> | [论文](https://arxiv.org/abs/2605.21470)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`AutoRPA`</sup> | AutoRPA: Efficient GUI Automation through LLM-Driven Code Synthesis from Interactions `桌面` <br> <sup><sub>*Minghao Chen, Xinyi Hu, Zhou Yu, Yufei Yin*</sub></sup> | [论文](https://arxiv.org/abs/2605.21082)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`SE-GA`</sup> | SE-GA: Memory-Augmented Self-Evolution for GUI Agents `移动端` <br> <sup><sub>*Shilong Jin, Lanjun Wang, Zhuosheng Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2605.16883)\|[代码](https://github.com/jinshilong-dev/SE-GA) |
| ICML<br><sup>2026</sup> | <sup>`Typed Actions`</sup> | Web Agents Should Use Typed Actions Instead of Click-Based Browsing `Web` <br> <sup><sub>*Linxi Jiang, Rui Xi, Zhijie Liu, Shuo Chen, Zhiqiang Lin, Suman Nath*</sub></sup> | [论文](https://arxiv.org/abs/2602.17245)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`EAM`</sup> | Executable Agentic Memory for GUI Agent `移动端` <br> <sup><sub>*Zerui Qin, Sheng Yue, Xingyuan Hua, Yongjian Fu, Ju Ren*</sub></sup> | [论文](https://arxiv.org/abs/2605.12294)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`DMS`</sup> | Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution <br> <sup><sub>*Hongze Mi, Yibo Feng, Wenjie Lu, Song Cao, Jinyuan Li, Yanming Li, Xuelin Zhang, Haotian Luo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.22528)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`DocOS`</sup> | DocOS: Towards Proactive Document-Guided Actions in GUI Agents `Web` <sub>![DocOS](https://img.shields.io/badge/DocOS-grey)</sub> <br> <sup><sub>*Jingjing Liu, Ziye Huang, Zihao Cheng, Zeming Liu, Jiahong Wu, Yuhang Guo, Kehai Chen, Yunhong Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.18048)\|代码 |
| ICLR<br><sup>2026</sup> | <sup>`CoAct-1`</sup> | CoAct-1: Computer-using Multi-Agent System with Coding Actions `桌面` <br> <sup><sub>*Linxin Song, Yutong Dai, Viraj Prabhu, Jieyu Zhang, Taiwei Shi, Li Li, Junnan Li, Silvio Savarese, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.03923)\|代码 |
| ICLR<br><sup>2026</sup> | <sup>`Web-CogReasoner`</sup> | Web-CogReasoner: Towards Multimodal Knowledge-Induced Cognitive Reasoning for Web Agents `Web` <br> <sup><sub>*Yuhan Guo, Cong Guo, Aiwen Sun, Hongliang He, Xinyu Yang, Yue Lu, Yingji Zhang, Xuntao Guo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.01858)\|[代码](https://github.com/Gnonymous/Web-CogReasoner) |
| CVPR<br><sup>2026</sup> | <sup>`StaR`</sup> | See, Think, Act: Teaching Multimodal Agents to Effectively Interact with GUI by Identifying Toggles `移动端` <br> <sup><sub>*Zongru Wu, Rui Mao, Zhiyuan Tian, Pengzhou Cheng, Tianjie Ju, Zheng Wu, Lingzhong Dong, Haiyue Sheng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.13615)\|[代码](https://github.com/ZrW00/StaR) |
| ECCV<br><sup>2026</sup> | <sup>`AnchorGUI`</sup> | AnchorGUI: Asymmetric Memory for Dual-Scale Learning in GUI Navigation `移动端` <br> <sup><sub>*Shengjie Jin, Zelong Sun, Hengbo Xu, Yanbiao Ma, Zhiwu Lu*</sub></sup> | [论文](https://arxiv.org/abs/2609.15457)\|代码 |
| ECCV<br><sup>2026</sup> | <sup>`--`</sup> | Learning from Failure: Inference-Time Self-Improvement for Computer-Use Agents `桌面` <br> <sup><sub>*Xueqiao Sun, Xiaohan Wang, Ludwig Schmidt, Serena Yeung-Levy, Yuhui Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2606.31270)\|代码 |
| ECCV<br><sup>2026</sup> | <sup>`GUIDE`</sup> | GUIDE: Resolving Domain Bias in GUI Agents through Real-Time Web Video Retrieval and Plug-and-Play Annotation `桌面` <br> <sup><sub>*Rui Xie, Zhi Gao, Chenrui Shi, Zirui Shang, Lu Chen, Qing Li*</sub></sup> | [论文](https://arxiv.org/abs/2603.26266)\|[项目主页](https://sharryXR.github.io/GUIDE/) |
| ACL<br><sup>2026</sup> | <sup>`PEEU`</sup> | Empowering GUI Agents via Autonomous Experience Exploration and Hindsight Experience Utilization for Task Planning `跨平台` <br> <sup><sub>*Tianyi Men, Zhuoran Jin, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao*</sub></sup> | [论文](https://arxiv.org/abs/2606.27330)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`VeriGUI`</sup> | Don't Act Blindly: Robust GUI Automation via Action-Effect Verification and Self-Correction `移动端` <br> <sup><sub>*Yuzhe Zhang, Xianwei Xue, Xingyong Wu, Mengke Chen, Chen Liu, Xinran He, Run Shao, Feiran Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.05477)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`--`</sup> | Why Do LLM-based Web Agents Fail? A Hierarchical Planning Perspective `Web` <br> <sup><sub>*Mohamed Aghzal, Gregory J. Stein, Ziyu Yao*</sub></sup> | [论文](https://arxiv.org/abs/2603.14248)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`WebClipper`</sup> | WebClipper: Efficient Evolution of Web Agents with Graph-based Trajectory Pruning `Web` <br> <sup><sub>*Junjie Wang, Zequn Xie, Dan Yang, Jie Feng, Yue Shen, Duolin Sun, Meixiu Long, Yihan Jiao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.12852)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`RISK`</sup> | RISK: A Framework for GUI Agents in E-commerce Risk Management `Web` <br> <sup><sub>*Renqi Chen, Zeyin Tao, Jianming Guo, Jingzhe Zhu, Yiheng Peng, Qingqing Sun, Tianyi Zhang, Shuai Chen*</sub></sup> | [论文](https://arxiv.org/abs/2509.21982)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`Mango`</sup> | Mango: Multi-Agent Web Navigation via Global-View Optimization `Web` <br> <sup><sub>*Weixi Tong, Yifeng Di, Tianyi Zhang*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.646/)\|[代码](https://github.com/VichyTong/Mango) |
| ACL<br><sup>2026</sup> | <sup>`Branch-and-Browse`</sup> | Branch-and-Browse: Efficient and Controllable Web Exploration with Tree-Structured Reasoning and Action Memory `Web` <br> <sup><sub>*Shiqi He, Yue Cui, Xinyu Ma, Yaliang Li, Bolin Ding, Mosharaf Chowdhury*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.838/)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`MaDS`</sup> | MaDS: Long-Horizon GUI Automation via Synergizing Dual-Layer Memory and Multi-Round Debate `移动端` <sub>![MaDS-Benchmark](https://img.shields.io/badge/MaDS--Benchmark-grey)</sub> <br> <sup><sub>*Pengchen Chen, Shi Chen, Qiming Ye, Xinli Chen, Xinran Li, Wei Xiang*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1202/)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`MAGNET`</sup> | MAGNET: Towards Adaptive GUI Agents with Memory-Driven Knowledge Evolution `移动端` <br> <sup><sub>*Libo Sun, Jiwen Zhang, Siyuan Wang, Zhongyu Wei*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1299/)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`PersonalAlign`</sup> | PersonalAlign: Hierarchical Implicit Intent Alignment for Personalized GUI Agent with Long-Term User-Centric Records `移动端` <sub>![AndroidIntent](https://img.shields.io/badge/AndroidIntent-grey)</sub> <br> <sup><sub>*Yibo Lyu, Gongwei Chen, Rui Shao, Weili Guan, Liqiang Nie*</sub></sup> | [论文](https://arxiv.org/abs/2601.09636)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`NestBrowse`</sup> | Nested Browser-Use Learning for Agentic Information Seeking `Web` <br> <sup><sub>*Baixuan Li, Jialong Wu, Wenbiao Yin, Kuan Li, Zhongwang Zhang, Huifeng Yin, Zhengwei Tao, Liwen Zhang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1049/)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`JarvisGUI`</sup> | JarvisGUI: Towards Cross-Device GUI Agents with Dynamic Task Composition `跨平台` <br> <sup><sub>*Zixiang Chen, Yuheng Lu, Zihao Cheng, Zeming Liu, Jizeng Bai, Ziye Huang, Zhiyin Lin, Zihan Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.10451)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`SCAFFOLD`</sup> | SCAFFOLD: Self-Improving Web Agents via Recursive Parametric Skill Abstraction `Web` <br> <sup><sub>*Bowei He, Xiaokun Zhang, Meng Ding, Xue Liu*</sub></sup> | [论文](https://arxiv.org/abs/2609.05511)\|[代码](https://github.com/BokwaiHo/SCAFFOLD) |
| EMNLP<br><sup>2026</sup> | <sup>`--`</sup> | Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents `Web` <br> <sup><sub>*Sina Hajimiri, Masih Aminbeidokhti, Jose Dolz, Ismail Ben Ayed, Issam H. Laradji, Spandana Gella, Nicolas Gontier*</sub></sup> | [论文](https://arxiv.org/abs/2606.15017)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`WebTraveler`</sup> | WebTraveler: A Multi-Agent Framework for Continuous Exploration in Website Traversal `Web` <br> <sup><sub>*Rongchang Li, Yang Shen, Gan Tang, Zizhao Zhang, Shuai Zhang, Haipang WU, Xi Li*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.903/)\|[代码](https://github.com/RongchangLi/WebTraveler) |
| EMNLP<br><sup>2026</sup> | <sup>`PRPF`</sup> | Perceive Before Reasoning: A Pre-Reasoning Perception Framework for Efficient and Reliable Proactive Mobile Agents `移动端` <br> <sup><sub>*Zhijie Ding, Weinan Hong, ZiCheng Zhu, Lei Li, Dezhi Kong, Wang Hao, Peng Zhou, Xuchu Jiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.03236)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`SCoR`</sup> | Beyond Planning: Sparse Context Reset for Long-Horizon GUI Agents `桌面` <br> <sup><sub>*Weiyao Huang, Xinye Wu, Zeming Liu, Xiaoyu Shen, Yunpu Ma*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.1634/)\|[代码](https://github.com/huia711/SCoR) |
| EMNLP<br><sup>2026</sup> | <sup>`WebSync`</sup> | WebSync: A Self-Evolving Web Agent Framework for Co-Evolving Strategic Advice and Executable Skills `Web` <br> <sup><sub>*Yuanlei Wang, Haohao Luo, Zihao Yi, Ying Shen, Liang Lin*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.2238/)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`Prune4Web`</sup> | Prune4Web: DOM Tree Pruning Programming for Web Agent `Web` <br> <sup><sub>*Jiayuan Zhang, Kaiquan Chen, Zhihao Lu, Enshen Zhou, Qian Yu, Jing Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2511.21398)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`Co-EPG`</sup> | Co-EPG: A Framework for Co-Evolution of Planning and Grounding in Autonomous GUI Agents `移动端` <br> <sup><sub>*Yuan Zhao, Hualei Zhu, Tingyu Jiang, Shen Li, Xiaohang Xu, Hao Henry Wang*</sub></sup> | [论文](https://arxiv.org/abs/2511.10705)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`HAR`</sup> | History-Aware Reasoning for GUI Agents `移动端` <br> <sup><sub>*Ziwei Wang, Leyang Yang, Xiaoxuan Tang, Sheng Zhou, Dajun Chen, Wei Jiang, Yong Li*</sub></sup> | [论文](https://arxiv.org/abs/2511.09127)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`EcoAgent`</sup> | EcoAgent: An Efficient Device-Cloud Collaborative Multi-Agent Framework for Mobile Automation `移动端` <br> <sup><sub>*Biao Yi, Xavier Hu, Yurun Chen, Shengyu Zhang, Hongxia Yang, Fan Wu*</sub></sup> | [论文](https://arxiv.org/abs/2505.05440)\|[代码](https://github.com/Yi-Biao/EcoAgent) |
| MobiCom<br><sup>2026</sup> | <sup>`V-Droid`</sup> | Advancing Mobile GUI Agents: A Verifier-Driven Approach to Practical Deployment `移动端` <br> <sup><sub>*Gaole Dai, Shiqi Jiang, Ting Cao, Yuanchun Li, Yuqing Yang, Rui Tan, Mo Li, Lili Qiu*</sub></sup> | [论文](https://arxiv.org/abs/2503.15937)\|[代码](https://github.com/V-Droid-Agent/V-Droid) |
| COLM<br><sup>2026</sup> | <sup>`Tool Illusion`</sup> | The Tool Illusion: Rethinking Tool Use in Web Agents `Web` <br> <sup><sub>*Renze Lou, Baolin Peng, Wenlin Yao, Qianhui Wu, Hao Cheng, Suman Nath, Wenpeng Yin, Jianfeng Gao*</sub></sup> | [论文](https://arxiv.org/abs/2604.03465)\|代码 |
| TMLR<br><sup>2026</sup> | <sup>`Terminal Agents`</sup> | Terminal Agents Suffice for Enterprise Automation `Web` <br> <sup><sub>*Patrice Bechard, Orlando Marquez Ayala, Emily Chen, Jordan Skelton, Sagar Davasam, Srinivas Sunkara, Vikas Yadav, Sai Rajeswar*</sub></sup> | [论文](https://arxiv.org/abs/2604.00073)\|[代码](https://github.com/ServiceNow/starshell) |
| TMLR<br><sup>2026</sup> | <sup>`FocusAgent`</sup> | FocusAgent: Simple Yet Effective Ways of Trimming the Large Context of Web Agents `Web` <br> <sup><sub>*Imene Kerboua, Sahar Omidi Shayegan, Megh Thakkar, Xing Han Lù, Léo Boisvert, Massimo Caccia, Jérémy Espinas, Alexandre Aussem, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2510.03204)\|代码 |
| TMLR<br><sup>2026</sup> | <sup>`Agent S3`</sup> | Scaling Agents for Computer Use `桌面` <br> <sup><sub>*Gonzalo Gonzalez-Pumariega, Vincent Tu, Chih-Lun Lee, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [论文](https://arxiv.org/abs/2510.02250)\|[代码](https://github.com/simular-ai/Agent-S) |
| ACL Findings<br><sup>2026</sup> | <sup>`LAMO`</sup> | Towards Scalable Lightweight GUI Agents via Multi-role Orchestration `移动端` <br> <sup><sub>*Ziwei Wang, Junjie Zheng, Leyang Yang, Sheng Zhou, Xiaoxuan Tang, Zhouhua Fang, Zhiwei Liu, Dajun Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.13488)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`UILoop`</sup> | What's Missing in Screen-to-Action? Towards a UI-in-the-Loop Paradigm for Multimodal GUI Reasoning `移动端` <br> <sup><sub>*Songze Li, Xiaoke Guo, Tianqi Liu, Biao Yi, Zhaoyan Gong, Zhiqiang Liu, Huajun Chen, Wen Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2604.06995)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`ExpSeek`</sup> | ExpSeek: Self-Triggered Experience Seeking for Web Agents `Web` <br> <sup><sub>*Wenyuan Zhang, Xinghua Zhang, Haiyang Yu, Shuaiyi Nie, Bingli Wu, Juwei Yue, Tingwen Liu, Yongbin Li*</sub></sup> | [论文](https://arxiv.org/abs/2601.08605)\|[代码](https://github.com/WYRipple/ExpSeek) |
| ACL Findings<br><sup>2026</sup> | <sup>`--`</sup> | Does Chain-of-Thought Reasoning Help Mobile GUI Agents? An Empirical Study `移动端` <br> <sup><sub>*Li Zhang, Longxi Gao, Mengwei Xu*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.392/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`HyMEM`</sup> | Hybrid Self-evolving Structured Memory for Computer-Use Agents `桌面` <br> <sup><sub>*Sibo Zhu, Wenyi WU, Kun Zhou, Stephen Wang, Biwei Huang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.549/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`WebDART`</sup> | WebDART: Dynamic Decomposition and Re-planning for Complex Web Tasks `Web` <br> <sup><sub>*Jingbo Yang, Bairu Hou, Wei Wei, Shiyu Chang, Yujia Bao*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.568/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`HiSA`</sup> | HiSA: Hierarchical State Abstraction for Scalable GUI Agents <br> <sup><sub>*Weiming Li, Hye-young Paik, Yulei Sui*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.581/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`WebUncertainty`</sup> | WebUncertainty: Dual-Level Uncertainty Driven Planning and Reasoning For Autonomous Web Agent `Web` <br> <sup><sub>*Lingfeng Zhang, Yongan Sun, Jinpeng Hu, Hui Ma, Ying Yang, Kuien Liu, Zenglin Shi, Meng Wang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.637/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`D-Artemis`</sup> | D-Artemis: A Deliberative Cognitive Framework for Mobile GUI Multi-Agents `移动端` <br> <sup><sub>*Hongze Mi, Yibo Feng, WenJie Lu, Yuqi Wang, Jinyuan Li, Song Cao, He Cui, Tengfei Tian, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.681/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`GUITester`</sup> | GUITester: Enabling GUI Agents for Exploratory Defect Discovery <sub>![GUITestBench](https://img.shields.io/badge/GUITestBench-grey)</sub> <br> <sup><sub>*Yifei Gao, Jiang Wu, Xiaoyi Chen, Yifan Yang, Zhe Cui, Tianyi Ma, Jiaming Zhang, Jitao Sang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.946/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`Me-Agent`</sup> | Me-Agent: A Personalized Mobile Agent with Two-Level User Habit Learning for Enhanced Interaction `移动端` <br> <sup><sub>*Shuoxin Wang, Chang Liu, Gowen Loo, Lifan Zheng, Kaiwen Wei, Huanqian Yan, Xinyi Zeng, Jingyuan Zhang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1211/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`WASP`</sup> | Web Sitemap Knowledge Can Enhance Autonomous Browsing `Web` <br> <sup><sub>*Yuyao Zhang, Hongyu Lu, Jiajie Jin, Hongjin Qian, Shiyu Li, Zhao Yang, Yutao Zhu, Ji-Rong Wen, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1465/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`LearnAct`</sup> | LearnAct: Few-Shot Mobile GUI Agent with a Unified Demonstration Benchmark `移动端` <sub>![LearnGUI](https://img.shields.io/badge/LearnGUI-grey)</sub> <br> <sup><sub>*Guangyi Liu, Pengxiang Zhao, Liang Liu, Zhiming Chen, Yuxiang Chai, Yaozhen Liang, WenHao Wang, Siheng Chen, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1491/)\|[项目主页](https://lgy0404.github.io/LearnAct) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`WebXSkill`</sup> | WebXSkill: Skill Learning for Autonomous Web Agents `Web` <br> <sup><sub>*Zhaoyang Wang, Qianhui Wu, Xuchao Zhang, Chaoyun Zhang, Wenlin Yao, Fazle Elahi Faisal, Baolin Peng, Si Qin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.13318)\|[代码](https://github.com/aiming-lab/WebXSkill) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ST-Lite`</sup> | ST-Lite: Training-Free KV Cache Compression with Spatio-Trajectory Guidance for Long-Horizon GUI Agents `移动端` <br> <sup><sub>*Bowen Zhou, Zhou Xu, Wanli Li, Jingyu Xiao, Pingan Gan, Haoqian Wang*</sub></sup> | [论文](https://arxiv.org/abs/2603.00188)\|[代码](https://github.com/BouwenZhou/ST-Lite) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`TraceWeaver`</sup> | TraceWeaver: Language-Conditioned Action Selection for Web Agents via Coupled Rollouts and Episodic Memory `Web` <br> <sup><sub>*Shuang Cao, Rui Li, Louise Ruihua Liu, Alexandre Duprey*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.51/)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`CUADebug`</sup> | CUADebug: Diagnosing and Repairing Computer-Use Agent Failures `桌面` <br> <sup><sub>*Weijia Zhang, Kunlun Zhu, Zeyi Liu, Yinting Chen, Tianyi Ma, Jiateng Liu, Jiaxun Zhang, Bingxuan Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.02643)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`SAPA`</sup> | SAPA: a Situation-Augmented Personalized web Agent `Web` <br> <sup><sub>*Qianyue Li, Bin Ji, Xiaodong Liu, Shasha Li, Xiaopeng Li, Yueyu Wang, Xinran Hong, Ma Jun, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.1001/)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`P2A`</sup> | Probe to Act: Elevating Browser-Use Agent via Active Visual Probing `Web` <br> <sup><sub>*Keliang Li, Heng Wang, Chen Hu, Daxin Jiang, Hong Chang, Shiguang Shan*</sub></sup> | [论文](https://arxiv.org/abs/2609.33646)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ASIL`</sup> | ASIL: Replacing Screenshot-and-Click with Structured State and Semantic Actions `桌面` <br> <sup><sub>*Rui Xie, Lu Chen*</sub></sup> | [论文](https://arxiv.org/abs/2608.26991)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | Modeling Distinct Human Interaction in Web Agents `Web` <sub>![CowCorpus](https://img.shields.io/badge/CowCorpus-grey)</sub> <br> <sup><sub>*Faria Huq, Zora Zhiruo Wang, Zhanqiu Guo, Venu Arvind Arangarajan, Tianyue Ou, Frank F. Xu, Shuyan Zhou, Graham Neubig, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.17588)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`ReVision`</sup> | ReVision: Scaling Computer-Use Agents via Temporal Visual Redundancy Reduction `桌面` <br> <sup><sub>*Amirhossein Abaskohi, Yuhang He, Peter West, Giuseppe Carenini, Pranit Chawla, Vibhav Vineet*</sub></sup> | [论文](https://arxiv.org/abs/2605.11212)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`Play2Code`</sup> | GUI Agents for Continual Game Generation `Web` <sub>![PlaytestArena](https://img.shields.io/badge/PlaytestArena-grey)</sub> <br> <sup><sub>*Yixu Huang, Bo Li, Li Na, Zhe Wang, Kaijie Chen, Haonan Ge, Qingyi Si, Yuanzhe Shen, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.1100/)\|代码 |
| CVPR Findings<br><sup>2026</sup> | <sup>`EchoTrail-GUI`</sup> | EchoTrail-GUI: Building Actionable Memory for GUI Agents via Critic-Guided Self-Exploration `移动端` <br> <sup><sub>*Runze Li, Yuwen Zhai, Bo Xu, LiWu Xu, Nian Shi, Wei Zhang, Ran Lin, Liang Wang*</sub></sup> | [论文](https://arxiv.org/abs/2512.19396)\|代码 |
| EMNLP Demo<br><sup>2026</sup> | <sup>`TraceFork`</sup> | TraceFork: A System for Inspecting GUI-Agent Trajectory Forks `Web` <br> <sup><sub>*Yuzhang Zhong, Stephen Xia*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-demos.15/)\|代码 |
| EMNLP Demo<br><sup>2026</sup> | <sup>`OmegaUse-SOP`</sup> | OmegaUse-SOP: SOP Engineering for Professional Computer Use from Human Demonstrations `桌面` <br> <sup><sub>*Yixiong Xiao, Lang An, Hucheng Yang, Pinxue Ma, Yongquan Chen, Jingjia Cao, Yusai Zhao, Ting Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.02149)\|代码 |
| ACL Industry<br><sup>2026</sup> | <sup>`ColorBrowserAgent`</sup> | ColorBrowserAgent: Complex Long-Horizon Browser Agent with Adaptive Knowledge Evolution `Web` <br> <sup><sub>*Jihong Wang, Jiamu Zhou, Weiming Zhang, Teng Wang, Weiwen Liu, Zhuosheng Zhang, Xingyu Lou, Weinan Zhang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-industry.46/)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`HybridCUA`</sup> | HybridCUA: Learning to Orchestrate GUI and CLI for Computer-Use Agents `桌面` <br> <sup><sub>*Tongbo Chen, Junbo Niu, Zhengxi Lu, Niu Lian, Fei Tang, Yuchen Yan, Yike Hong, Yong Du, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.38008)\|[代码](https://github.com/ZJU-REAL/HybridCUA) |
| arXiv<br><sup>2026</sup> | <sup>`AppAgent-Claw`</sup> | AppAgent-Claw: CLI Is All You Need for GUI Automation `移动端` <br> <sup><sub>*Zhixue Song, Zhiheng Zhang, Yi Song, Chi Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2606.05171)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Multi-Agent Computer Use `桌面` <br> <sup><sub>*Jing Yu Koh, Ruslan Salakhutdinov, Daniel Fried*</sub></sup> | [论文](https://arxiv.org/abs/2606.01533)\|[项目主页](https://jykoh.com/multi-agent-computer-use/) |
| arXiv<br><sup>2026</sup> | <sup>`VLAA-GUI`</sup> | VLAA-GUI: Knowing When to Stop, Recover, and Search, A Modular Framework for GUI Automation `桌面` <br> <sup><sub>*Qijun Han, Haoqin Tu, Zijun Wang, Haoyue Dai, Yiyang Zhou, Nancy Lau, Alvaro A. Cardenas, Yuhui Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.21375)\|[代码](https://github.com/UCSC-VLAA/VLAA-GUI) |
| arXiv<br><sup>2026</sup> | <sup>`ClawGUI`</sup> | ClawGUI: A Unified Framework for Training, Evaluating, and Deploying GUI Agents `移动端` <br> <sup><sub>*Fei Tang, Zhiqiong Lu, Boxuan Zhang, Weiming Lu, Jun Xiao, Yueting Zhuang, Yongliang Shen*</sub></sup> | [论文](https://arxiv.org/abs/2604.11784)\|[代码](https://github.com/ZJU-REAL/ClawGUI) |
| arXiv<br><sup>2026</sup> | <sup>`mobile-use`</sup> | Do Multi-Agents Dream of Electric Screens? Achieving 100% on AndroidWorld Through Task Decomposition `移动端` <br> <sup><sub>*Pierre-Louis Favreau, Jean-Pierre Lo, Clement Guiguet, Charles Simon-Meunier, Nicolas Dehandschoewercker, Allen G. Roush, Judah Goldfeder, Ravid Shwartz-Ziv*</sub></sup> | [论文](https://arxiv.org/abs/2602.07787)\|[代码](https://github.com/minitap-ai/mobile-use) |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Skill`</sup> | CUA-Skill: Develop Skills for Computer Using Agent `桌面` <br> <sup><sub>*Tianyi Chen, Yinheng Li, Michael Solodko, Sen Wang, Nan Jiang, Tingyuan Cui, Junheng Hao, Jongwoo Ko, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.21123)\|[代码](https://github.com/microsoft/cua_skill) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Symphony`</sup> | OS-Symphony: A Holistic Framework for Robust and Generalist Computer-Using Agent `桌面` <br> <sup><sub>*Bowen Yang, Kaiming Jin, Zhenyu Wu, Zhaoyang Liu, Qiushi Sun, Zehao Li, JingJing Xie, Zhoumianze Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.07779)\|[代码](https://github.com/OS-Copilot/OS-Symphony) |
| arXiv<br><sup>2026</sup> | <sup>`ShowUI-Aloha`</sup> | ShowUI-Aloha: Human-Taught GUI Agent `桌面` <br> <sup><sub>*Yichun Zhang, Xiangwu Guo, Yauhong Goh, Jessica Hu, Zhiheng Chen, Xin Wang, Difei Gao, Mike Zheng Shou*</sub></sup> | [论文](https://arxiv.org/abs/2601.07181)\|[代码](https://github.com/showlab/ShowUI-Aloha) |

</details>

<details>
<summary><h3>2025</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2025</sup> | <sup>`AWM`</sup> | Agent Workflow Memory `Web` <br> <sup><sub>*Zora Zhiruo Wang, Jiayuan Mao, Daniel Fried, Graham Neubig*</sub></sup> | [论文](https://arxiv.org/abs/2409.07429)\|[代码](https://github.com/zorazrw/agent-workflow-memory) |
| ICML<br><sup>2025</sup> | <sup>`Cradle`</sup> | Cradle: Empowering Foundation Agents Towards General Computer Control `桌面/游戏` <br> <sup><sub>*Weihao Tan, Wentao Zhang, Xinrun Xu, Haochong Xia, Ziluo Ding, Boyu Li, Bohan Zhou, Junpeng Yue, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2403.03186)\|[代码](https://github.com/BAAI-Agents/Cradle) |
| ICLR<br><sup>2025</sup> | <sup>`AgentOccam`</sup> | AgentOccam: A Simple Yet Strong Baseline for LLM-Based Web Agents `Web` <br> <sup><sub>*Ke Yang, Yao Liu, Sapana Chaudhary, Rasool Fakoor, Pratik Chaudhari, George Karypis, Huzefa Rangwala*</sub></sup> | [论文](https://arxiv.org/abs/2410.13825)\|[代码](https://github.com/amazon-science/AgentOccam) |
| ICLR<br><sup>2025</sup> | <sup>`Agent S`</sup> | Agent S: An Open Agentic Framework that Uses Computers Like a Human `桌面` <br> <sup><sub>*Saaket Agashe, Jiuzhou Han, Shuyu Gan, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [论文](https://arxiv.org/abs/2410.08164)\|[代码](https://github.com/simular-ai/Agent-S) |
| NAACL<br><sup>2025</sup> | <sup>`MobA`</sup> | MobA: Multifaceted Memory-Enhanced Adaptive Planning for Efficient Mobile Task Automation `移动端` <br> <sup><sub>*Zichen Zhu, Hao Tang, Yansi Li, Dingye Liu, Hongshen Xu, Kunyao Lan, Danyang Zhang, Yixuan Jiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.13757)\|[代码](https://github.com/OpenDFM/MobA) |
| NAACL<br><sup>2025</sup> | <sup>`UFO`</sup> | UFO: A UI-Focused Agent for Windows OS Interaction `Windows` <br> <sup><sub>*Chaoyun Zhang, Liqun Li, Shilin He, Xu Zhang, Bo Qiao, Si Qin, Minghua Ma, Yu Kang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2402.07939)\|[代码](https://github.com/microsoft/UFO) |
| COLM<br><sup>2025</sup> | <sup>`Agent S2`</sup> | Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents `桌面` <br> <sup><sub>*Saaket Agashe, Kyle Wong, Vincent Tu, Jiachen Yang, Ang Li, Xin Eric Wang*</sub></sup> | [论文](https://arxiv.org/abs/2504.00906)\|[代码](https://github.com/simular-ai/Agent-S) |
| CHI<br><sup>2025</sup> | <sup>`AppAgent`</sup> | AppAgent: Multimodal Agents as Smartphone Users `移动端` <br> <sup><sub>*Chi Zhang, Zhao Yang, Jiaxuan Liu, Yanda Li, Yucheng Han, Xin Chen, Zebiao Huang, Bin Fu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2312.13771)\|[代码](https://github.com/TencentQQGYLab/AppAgent) |
| MobiSys<br><sup>2025</sup> | <sup>`AutoDroid-V2`</sup> | AutoDroid-V2: Boosting SLM-based GUI Agents via Code Generation `移动端` <br> <sup><sub>*Hao Wen, Shizuo Tian, Borislav Pavlov, Wenjie Du, Yixuan Li, Ge Chang, Shanhui Zhao, Jiacheng Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.18116)\|[代码](https://github.com/MobileLLM/AutoDroid-V2) |
| TMLR<br><sup>2025</sup> | <sup>`UFO²`</sup> | UFO2: The Desktop AgentOS `Windows` <br> <sup><sub>*Chaoyun Zhang, He Huang, Chiming Ni, Jian Mu, Si Qin, Shilin He, Lu Wang, Fangkai Yang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2504.14603)\|[代码](https://github.com/microsoft/UFO) |
| arXiv<br><sup>2025</sup> | <sup>`PC-Agent`</sup> | PC-Agent: A Hierarchical Multi-Agent Collaboration Framework for Complex Task Automation on PC `Windows` <br> <sup><sub>*Haowei Liu, Xi Zhang, Haiyang Xu, Yuyang Wanyan, Junyang Wang, Ming Yan, Ji Zhang, Chunfeng Yuan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2502.14282)\|[代码](https://github.com/X-PLUG/MobileAgent) |
| arXiv<br><sup>2025</sup> | <sup>`Mobile-Agent-E`</sup> | Mobile-Agent-E: Self-Evolving Mobile Assistant for Complex Tasks `移动端` <br> <sup><sub>*Zhenhailong Wang, Haiyang Xu, Junyang Wang, Xi Zhang, Ming Yan, Ji Zhang, Fei Huang, Heng Ji*</sub></sup> | [论文](https://arxiv.org/abs/2501.11733)\|[代码](https://github.com/X-PLUG/MobileAgent) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2024</sup> | <sup>`Mobile-Agent-v2`</sup> | Mobile-Agent-v2: Mobile Device Operation Assistant with Effective Navigation via Multi-Agent Collaboration `移动端` <br> <sup><sub>*Junyang Wang, Haiyang Xu, Haitao Jia, Xi Zhang, Ming Yan, Weizhou Shen, Ji Zhang, Fei Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.01014)\|[代码](https://github.com/X-PLUG/MobileAgent) |
| ICML<br><sup>2024</sup> | <sup>`SeeAct`</sup> | GPT-4V(ision) is a Generalist Web Agent, if Grounded `Web` <br> <sup><sub>*Boyuan Zheng, Boyu Gou, Jihyung Kil, Huan Sun, Yu Su*</sub></sup> | [论文](https://arxiv.org/abs/2401.01614)\|[代码](https://github.com/OSU-NLP-Group/SeeAct) |
| ICLR<br><sup>2024</sup> | <sup>`Synapse`</sup> | Synapse: Trajectory-as-Exemplar Prompting with Memory for Computer Control `Web` <br> <sup><sub>*Longtao Zheng, Rundong Wang, Xinrun Wang, Bo An*</sub></sup> | [论文](https://arxiv.org/abs/2306.07863)\|[代码](https://github.com/ltzheng/Synapse) |
| MobiCom<br><sup>2024</sup> | <sup>`AutoDroid`</sup> | AutoDroid: LLM-powered Task Automation in Android `移动端` <br> <sup><sub>*Hao Wen, Yuanchun Li, Guohong Liu, Shanhui Zhao, Tao Yu, Toby Jia-Jun Li, Shiqi Jiang, Yunhao Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2308.15272)\|[代码](https://github.com/MobileLLM/AutoDroid) |
| arXiv<br><sup>2024</sup> | <sup>`--`</sup> | The Dawn of GUI Agent: A Preliminary Case Study with Claude 3.5 Computer Use `桌面` <br> <sup><sub>*Siyuan Hu, Mingyu Ouyang, Difei Gao, Mike Zheng Shou*</sub></sup> | [论文](https://arxiv.org/abs/2411.10323)\|[代码](https://github.com/showlab/computer_use_ootb) |
| arXiv<br><sup>2024</sup> | <sup>`AppAgent v2`</sup> | AppAgent v2: Advanced Agent for Flexible Mobile Interactions `移动端` <br> <sup><sub>*Yanda Li, Chi Zhang, Wenjia Jiang, Wanqi Yang, Bin Fu, Pei Cheng, Xin Chen, Ling Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2408.11824)\|代码 |
| arXiv<br><sup>2024</sup> | <sup>`Agent-E`</sup> | Agent-E: From Autonomous Web Navigation to Foundational Design Principles in Agentic Systems `Web` <br> <sup><sub>*Tamer Abuelsaad, Deepak Akkil, Prasenjit Dey, Ashish Jagmohan, Aditya Vempaty, Ravi Kokku*</sub></sup> | [论文](https://arxiv.org/abs/2407.13032)\|[代码](https://github.com/EmergenceAI/Agent-E) |
| arXiv<br><sup>2024</sup> | <sup>`OS-Copilot`</sup> | OS-Copilot: Towards Generalist Computer Agents with Self-Improvement `桌面` <br> <sup><sub>*Zhiyong Wu, Chengcheng Han, Zichen Ding, Zhenmin Weng, Zhoumianze Liu, Shunyu Yao, Tao Yu, Lingpeng Kong*</sub></sup> | [论文](https://arxiv.org/abs/2402.07456)\|[代码](https://github.com/OS-Copilot/OS-Copilot) |
| arXiv<br><sup>2024</sup> | <sup>`Mobile-Agent`</sup> | Mobile-Agent: Autonomous Multi-Modal Mobile Device Agent with Visual Perception `移动端` <br> <sup><sub>*Junyang Wang, Haiyang Xu, Jiabo Ye, Ming Yan, Weizhou Shen, Ji Zhang, Fei Huang, Jitao Sang*</sub></sup> | [论文](https://arxiv.org/abs/2401.16158)\|[代码](https://github.com/X-PLUG/MobileAgent) |

</details>

<details>
<summary><h3>2023 及更早</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| arXiv<br><sup>2023</sup> | <sup>`MM-Navigator`</sup> | GPT-4V in Wonderland: Large Multimodal Models for Zero-Shot Smartphone GUI Navigation `移动端` <br> <sup><sub>*An Yan, Zhengyuan Yang, Wanrong Zhu, Kevin Lin, Linjie Li, Jianfeng Wang, Jianwei Yang, Yiwu Zhong, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2311.07562)\|[代码](https://github.com/zzxslp/MM-Navigator) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="world-models">🌍 世界模型与规划</h2></summary>

> 面向 GUI 智能体的基于模型的规划、GUI 世界模型（下一屏 / 状态转移预测）、测试时搜索与前瞻。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((世界模型与规划))
    像素世界模型
      MobileDreamer
      AutoGUIWorld
    代码渲染世界模型
      Code2World
      gWorld
      AppDeltaWorld
    文本与结构化世界模型
      WMA
      WebDreamer
      WebWorld
      MKD2World
    隐空间与判别式世界模型
      LGWM
      Latent World Action Model
      Discriminative World Models
    用于训练的世界模型
      DynaWeb
      CoMAP
      WM-R1
      MIRAGE
    搜索与测试时扩展
      Tree Search
      Agent Alpha
      CATTS
      GAIA
    分析与基准
      GUI-CC
      StateAliasBench
      Decision Value of GUI World Models
      RAG-PJ
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICML<br><sup>2026</sup> | <sup>`gWorld`</sup> | Generative Visual Code Mobile World Models `移动端` <br> <sup><sub>*Woosung Koh, Sungjun Han, Segyu Lee, Se-Young Yun, Jamin Shin*</sub></sup> | [论文](https://arxiv.org/abs/2602.01576)\|[代码](https://github.com/trillion-labs/gWorld) |
| ECCV<br><sup>2026</sup> | <sup>`GAIA`</sup> | GAIA: A Data Flywheel System for Training GUI Test-Time Scaling Critic Models `移动端` <br> <sup><sub>*Shaokang Wang, Pei Fu, Ruoceng Zhang, Shaojie Zhang, Xiuwen Xi, Jiahui Yang, Bin Qin, Ying Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.18197)\|[代码](https://github.com/SeerRay-Lab/GAIA) |
| EMNLP<br><sup>2026</sup> | <sup>`CoMAP`</sup> | CoMAP: Co-Evolving World Models and Agent Policies for LLM Agents `Web` <br> <sup><sub>*Youwei Liu, Jian Wang, Hanlin Wang, Wenjie Li*</sub></sup> | [论文](https://arxiv.org/abs/2606.02372)\|[代码](https://github.com/loyiv/CoMAP) |
| EMNLP<br><sup>2026</sup> | <sup>`MobileWorldBench`</sup> | MobileWorldBench: Towards Semantic World Modeling For Mobile Agents `移动端` <sub>![MobileWorldBench](https://img.shields.io/badge/MobileWorldBench-grey)</sub> <br> <sup><sub>*Shufan Li, Konstantinos Kallidromitis, Akash Gokul, Yusuke Kato, Kazuki Kozuka, Aditya Grover*</sub></sup> | [论文](https://arxiv.org/abs/2512.14014)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`GUI-CC`</sup> | GUI-CC: Benchmarking Contextual Consistency of GUI World Models as Agent Environments `跨平台` <sub>![GUI-CC](https://img.shields.io/badge/GUI--CC-grey)</sub> <br> <sup><sub>*Lin Fu, Zheyuan Yang, Tianhui Zhang, Jinbiao Wei, Guo Gan, Boxu Liu, Yilun Zhao, Yu Rong*</sub></sup> | [论文](https://arxiv.org/abs/2609.00048)\|[代码](https://github.com/Fu-Fu-Fu-Fu/GUI-CC) |
| arXiv<br><sup>2026</sup> | <sup>`MKD2World`</sup> | MKD2World: A Typed Spatial MarkDown World Model For Web Agents `Web` <br> <sup><sub>*Zhihao Nan, Sifan Zhou, Yiming Cheng, Jinkai Zheng, Zheng Zhu, Si Shi, Ming Li, Fei Yu*</sub></sup> | [论文](https://arxiv.org/abs/2611.06544)\|[代码](https://github.com/OmniAI-Lab-CUHKSZ/MKD2World) |
| arXiv<br><sup>2026</sup> | <sup>`RAG-PJ`</sup> | Computer-Use Agents Gain Little Benefit from a World Model When Conditioned on Tutorials `桌面` <br> <sup><sub>*Anh Nguyen, Tianyi Xu, Phat Tran, Harry Yu, Huazheng Wang, Stefan Lee*</sub></sup> | [论文](https://arxiv.org/abs/2611.04073)\|[代码](https://github.com/realjoenguyen/RAGPJ-official) |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Beyond Next-Screen Prediction: The Decision Value of GUI World Models `跨平台` <br> <sup><sub>*Sizhe Tang, Hanhan Zhou, Jeffrey Svajlenko, Rashmi Gangadharaiah*</sub></sup> | [论文](https://arxiv.org/abs/2610.24372)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Latent World Action Model for GUI Agents `跨平台` <br> <sup><sub>*Seungjun Yu, Hojun Choi, Seojeong Park, Jaeyo Shin, Hyunjung Shim*</sub></sup> | [论文](https://arxiv.org/abs/2610.14228)\|[代码](https://github.com/sjyu001/latent2world) |
| arXiv<br><sup>2026</sup> | <sup>`LGWM`</sup> | Right Screen, Wrong Transition: World Models as Verifiers for GUI Agents `跨平台` <br> <sup><sub>*Jiaming Zhang, Xuan Wang, Fuyao Zhang, Yang Cao, Lingjuan Lyu, Wei Yang Bryan Lim*</sub></sup> | [论文](https://arxiv.org/abs/2610.11942)\|[代码](https://github.com/jiamingzhang94/lgwm) |
| arXiv<br><sup>2026</sup> | <sup>`AutoGUIWorld`</sup> | AutoGUIWorld: Image Generators as Visual World Models for GUI Agent `跨平台` <br> <sup><sub>*Cheng Yang, Yifan Wu, Yutao Huang, Zhaohua Zhang, Beiduo Chen, Muxi Chen, Chenchen Zhao, Hexuan Deng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.01215)\|[代码](https://github.com/ImYangC7/AutoGUIWorld) |
| arXiv<br><sup>2026</sup> | <sup>`StateAliasBench`</sup> | The GUI Is Not the State: Diagnosing State Aliasing in GUI World Models `跨平台` <sub>![StateAliasBench](https://img.shields.io/badge/StateAliasBench-grey)</sub> <br> <sup><sub>*Dongsheng Liu, Chao Jin, Wenkui Yang, Hejin Wang, Junwei Yang, Zeren Zhang, Ziwei Chen, Huaibo Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.32679)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | Discriminative World Models for Web Agents `Web` <br> <sup><sub>*Kelvin Li, Dhruv Pendharkar, Anish Pahilajani, Chuyi Shang, Leon Oks, Leonid Karlinsky, Rogerio Feris, Trevor Darrell, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.02885)\|[项目主页](https://dhruvpendharkar.github.io/dwm/) |
| arXiv<br><sup>2026</sup> | <sup>`WM-R1`</sup> | WM-R1: Training GUI Agents to Reason and leverage World Models with Reinforcement Learning `移动端` <br> <sup><sub>*Yu Han, Tianwen Qian*</sub></sup> | [论文](https://arxiv.org/abs/2608.27508)\|[代码](https://github.com/genalyu/WM-R1) |
| arXiv<br><sup>2026</sup> | <sup>`AppDeltaWorld`</sup> | AppDeltaWorld: Transition-Grounded Delta Code World Model for Mobile GUI Agents `移动端` <br> <sup><sub>*Weikai Xu, Yunren Feng, Haoxiang Lei, Kun Huang, Yuxuan Liu, Kang Zhao, Xiaolin Hu, Shuo Shang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.05891)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`MIRAGE`</sup> | MIRAGE: Mobile Agents with Implicit Reasoning and Generative World Models `移动端` <br> <sup><sub>*Zhichao Yang, Yuanze Hu, Haojie Hao, Longkun Hao, Dongshuo Huang, Hongyu Lin, Gen Li, Lanqing Hong, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.04627)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`--`</sup> | How Mobile World Model Guides GUI Agents? `移动端` <br> <sup><sub>*Weikai Xu, Kun Huang, Yunren Feng, Jiaxing Li, Yuhan Chen, Yuxuan Liu, Zhizheng Jiang, Heng Qu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.10347)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`WebWorld`</sup> | WebWorld: A Large-Scale World Model for Web Agent Training `Web` <br> <sup><sub>*Zikai Xiao, Jianhong Tu, Chuhang Zou, Yuxin Zuo, Zhi Li, Peng Wang, Bowen Yu, Fei Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.14721)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`CATTS`</sup> | Agentic Test-Time Scaling for WebAgents `Web` <br> <sup><sub>*Nicholas Lee, Lutfi Eren Erdogan, Chris Joseph John, Surya Krishnapillai, Michael W. Mahoney, Kurt Keutzer, Amir Gholami*</sub></sup> | [论文](https://arxiv.org/abs/2602.12276)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`Code2World`</sup> | Code2World: A GUI World Model via Renderable Code Generation `移动端` <br> <sup><sub>*Yuhao Zheng, Li'an Zhong, Yi Wang, Rui Dai, Kaikui Liu, Xiangxiang Chu, Linyuan Lv, Philip Torr, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.09856)\|[代码](https://github.com/AMAP-ML/Code2World) |
| arXiv<br><sup>2026</sup> | <sup>`Agent Alpha`</sup> | Agent Alpha: Tree Search Unifying Generation, Exploration and Evaluation for Computer-Use Agents `桌面` <br> <sup><sub>*Sizhe Tang, Rongqian Chen, Tian Lan*</sub></sup> | [论文](https://arxiv.org/abs/2602.02995)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`DynaWeb`</sup> | DynaWeb: Model-Based Reinforcement Learning of Web Agents `Web` <br> <sup><sub>*Hang Ding, Peidong Liu, Junqiao Wang, Ziwei Ji, Meng Cao, Rongzhao Zhang, Lynn Ai, Eric Yang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.22149)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`MobileDreamer`</sup> | MobileDreamer: Generative Sketch World Model for GUI Agent `移动端` <br> <sup><sub>*Yilin Cao, Yufeng Zhong, Zhixiong Zeng, Siran Dai, Liming Zheng, Jing Huang, Haibo Qiu, Peng Shi, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.04035)\|代码 |

</details>

<details>
<summary><h3>2025 及更早</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2025</sup> | <sup>`WMA`</sup> | Web Agents with World Models: Learning and Leveraging Environment Dynamics in Web Navigation `Web` <br> <sup><sub>*Hyungjoo Chae, Namyoung Kim, Kai Tzu-iunn Ong, Minju Gwak, Gwanwoo Song, Jihoon Kim, Sunghwan Kim, Dongha Lee, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.13232)\|[代码](https://github.com/kyle8581/WMA-Agents) |
| TMLR<br><sup>2025</sup> | <sup>`WebDreamer`</sup> | Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents `Web` <br> <sup><sub>*Yu Gu, Kai Zhang, Yuting Ning, Boyuan Zheng, Boyu Gou, Tianci Xue, Cheng Chang, Sanjari Srivastava, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.06559)\|[代码](https://github.com/OSU-NLP-Group/WebDreamer) |
| TMLR<br><sup>2025</sup> | <sup>`Tree Search`</sup> | Tree Search for Language Model Agents `Web` <br> <sup><sub>*Jing Yu Koh, Stephen McAleer, Daniel Fried, Ruslan Salakhutdinov*</sub></sup> | [论文](https://arxiv.org/abs/2407.01476)\|[代码](https://github.com/kohjingyu/search-agents) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="reinforcement-learning">🏋️ 强化学习与自我进化</h2></summary>

> 离线 / 在线强化学习、R1 风格的强化微调、奖励建模与自我改进。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((强化学习与自我进化))
    R1 风格强化微调
      UI-R1
      GUI-R1
      InfiGUI-R1
      GUI-G1 · GUI-G²
      SE-GUI
      UI-AGILE
    在线多轮 RL
      DigiRL
      WebRL
      ARPO
      MobileGUI-RL
      SCALECUA
      OpenWebRL · AsyncWebRL
    价值与信用分配
      Digi-Q
      Agent Q
      ICA
      SOLAR-RL
    奖励模型与验证器
      ProRe
      WebArbiter
      OS-Themis
      VeriCUA · VAGEN
      ExeVRM
      OSReward
    自我进化与持续学习
      UI-Genie
      ZeroGUI
      UI-Voyager
      UI-Mem
      CGL · Continual GUI Agents
    可扩展训练系统
      DistRL
      RLAnything
      Android Coach
      GUI-SD-v2
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`MiRA`</sup> | A Subgoal-driven RL Framework for Improving Long-Horizon Web Agents `Web` <br> <sup><sub>*Taiyi Wang, Sian Gooding, Florian Hartmann, Oriana Riva, Edward Grefenstette*</sub></sup> | [论文](https://arxiv.org/abs/2611.39550)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`ACuRL`</sup> | Autonomous Continual Learning for Environment Adaptation of Computer-Use Agents `桌面` <br> <sup><sub>*Tianci Xue, Zeyi Liao, Tianneng Shi, Zilu Wang, Kai Zhang, Dawn Song, Yu Su, Huan Sun*</sub></sup> | [论文](https://arxiv.org/abs/2602.10356)\|[代码](https://github.com/OSU-NLP-Group/ACuRL) |
| NeurIPS<br><sup>2026</sup> | <sup>`CLIFT`</sup> | CLIFT: Conformal Self-Verification for Web Agent Training and Test-Time Scaling `Web` <br> <sup><sub>*Yifan Zhang, Yutong Dai, Viraj Prabhu, Zhiyuan Hu, Ran Xu, Zeyuan Chen*</sub></sup> | [论文](https://arxiv.org/abs/2610.06829)\|[项目主页](https://huggingface.co/spaces/CoderDoge/CLIFT) |
| ICML<br><sup>2026</sup> | <sup>`Faithful-Agent`</sup> | Faithful Mobile GUI Agents with Guided Advantage Estimator `移动端` <br> <sup><sub>*Haowen Hu, Pengzhou Cheng, Zheng Wu, Lingzhong Dong, Gongshen Liu, Zhuosheng Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2605.01208)\|[代码](https://github.com/Dreamer777hhw/Faithful-Agent) |
| ICML<br><sup>2026</sup> | <sup>`SEAgent`</sup> | SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience `桌面` <br> <sup><sub>*Zeyi Sun, Ziyu Liu, Yuhang Zang, Yuhang Cao, Xiaoyi Dong, Tong Wu, Dahua Lin, Jiaqi Wang*</sub></sup> | [论文](https://arxiv.org/abs/2508.04700)\|[代码](https://github.com/SunzeY/SEAgent) |
| ICML<br><sup>2026</sup> | <sup>`CUARewardBench`</sup> | CUARewardBench: A Benchmark for Evaluating Reward Models for Computer-Using Agents `桌面` <sub>![CUARewardBench](https://img.shields.io/badge/CUARewardBench-grey)</sub> <br> <sup><sub>*Haojia Lin, Xiaoyu Tan, Yulei Qin, Zihan Xu, Yuchen Shi, Zongyi Li, Gang Li, Shaofei Cai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2510.18596)\|[代码](https://github.com/Tencent/CUARewardBench) |
| ICLR<br><sup>2026</sup> | <sup>`WebArbiter`</sup> | WebArbiter: A Principle-Guided Reasoning Process Reward Model for Web Agents `Web` <br> <sup><sub>*Yao Zhang, Shijie Tang, Zeyu Li, Zhen Han, Volker Tresp*</sub></sup> | [论文](https://arxiv.org/abs/2601.21872)\|[代码](https://github.com/yaoz720/GroundedPRM) |
| ICLR<br><sup>2026</sup> | <sup>`ProRe`</sup> | ProRe: A Proactive Reward System for GUI Agents via Reasoner-Actor Collaboration `移动端` <br> <sup><sub>*Gaole Dai, Shiqi Jiang, Ting Cao, Yuqing Yang, Yuanchun Li, Rui Tan, Mo Li, Lili Qiu*</sub></sup> | [论文](https://arxiv.org/abs/2509.21823)\|[代码](https://github.com/V-Droid-Agent/ProRe) |
| ICLR<br><sup>2026</sup> | <sup>`SGV`</sup> | Let's Think in Two Steps: Mitigating Agreement Bias in MLLMs with Self-Grounded Verification `跨平台` <br> <sup><sub>*Moises Andrade, Joonhyuk Cha, Brandon Ho, Vriksha Srihari, Karmesh Yadav, Zsolt Kira*</sub></sup> | [论文](https://arxiv.org/abs/2507.11662)\|[项目主页](https://mshalimay.github.io/agreement-bias-sgv/) |
| CVPR<br><sup>2026</sup> | <sup>`--`</sup> | Training High-Level Schedulers with Execution-Feedback Reinforcement Learning for Long-Horizon GUI Automation `移动端` <br> <sup><sub>*Zehao Deng, Tianjie Ju, Zheng Wu, Zhuosheng Zhang, Gongshen Liu*</sub></sup> | [论文](https://arxiv.org/abs/2511.22235)\|[代码](https://github.com/hehehahi4/CES) |
| CVPR<br><sup>2026</sup> | <sup>`UI-AGILE`</sup> | UI-AGILE: Advancing GUI Agents with Effective Reinforcement Learning and Precise Inference-Time Grounding `跨平台` <br> <sup><sub>*Shuquan Lian, Yuhang Wu, Jia Ma, Yifan Ding, Zihan Song, Bingqi Chen, Xiawu Zheng, Hui Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.22025)\|[代码](https://github.com/KDEGroup/UI-AGILE) |
| ECCV<br><sup>2026</sup> | <sup>`WebLearner`</sup> | Guiding the Blind: Generalizing GUI Agents to Unseen Websites via Multimodal Tutorials `Web` <sub>![WebOne](https://img.shields.io/badge/WebOne-grey)</sub> <br> <sup><sub>*Xinwei Long, Kai Tian, Peng Xu, Weibo Gao, Yihua Shao, Guoli Jia, Haozhe Geng, Sa Yang, et al.*</sub></sup> | [论文](https://eccv.ecva.net/virtual/2026/poster/4245)\|代码 |
| ECCV<br><sup>2026</sup> | <sup>`VisCritic`</sup> | VisCritic: Visual State Comparison as Process Reward for GUI Agents <br> <sup><sub>*Jiachen Qian*</sub></sup> | [论文](https://arxiv.org/abs/2606.24525)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`EMPO`</sup> | Experience-driven Multi-turn Reinforcement Learning for GUI Agents `移动端` <br> <sup><sub>*Zhengxi Lu, Jiabo Ye, Fei Tang, Yongliang Shen, Haiyang Xu, Ziwei Zheng, Weiming Lu, Ming Yan, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.428/)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`BEPA`</sup> | From Off-Policy to On-Policy: Enhancing GUI Agents via Bi-level Expert-to-Policy Assimilation `桌面` <br> <sup><sub>*Zezhou Wang, Ziyun Zhang, Xiaoyi Zhang, Zhuzhong Qian, Yan Lu*</sub></sup> | [论文](https://arxiv.org/abs/2601.05787)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`Mobile-R1`</sup> | Mobile-R1: Towards Interactive Capability for VLM-Based Mobile Agent via Systematic Training `移动端` <br> <sup><sub>*Jihao Gu, Qihang Ai, Yingyao Wang, Pi Bu, Jingxuan Xing, Yue Cao, Zekun Zhu, Wei Jiang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1422/)\|[项目主页](https://mobile-r1.github.io/Mobile-R1) |
| ACL<br><sup>2026</sup> | <sup>`InquireMobile`</sup> | InquireMobile: Teaching VLM-based Mobile Agent to Request Human Assistance via Reinforcement Fine-Tuning `移动端` <br> <sup><sub>*Qihang Ai, Pi Bu, Yue Cao, Yingyao Wang, Jihao Gu, Jingxuan Xing, Zekun Zhu, Wei Jiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2508.19679)\|[项目主页](https://bit-aqh.github.io/InquireMobile/homepage) |
| EMNLP<br><sup>2026</sup> | <sup>`GSAR`</sup> | GSAR: Goal-State-Anchor Rewards for Mobile GUI Agents with Self-Evolving Data Synthesis `移动端` <br> <sup><sub>*Long Zhang, Yuhan Chen, Chaoran Zhang, Wanxia Cao, Kun Huang, Pengzhi Gao, Wei Liu, Jian Luan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.22847)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`ICA`</sup> | ICA: Information-Aware Credit Assignment for Visually Grounded Long-Horizon Information-Seeking Agents `Web` <br> <sup><sub>*Cong Pang, Xuyu Feng, Yujie Yi, Jiaqi Su, Zixuan Chen, Jiawei Hong, Tiankuo Yao, Nang Yuan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.10863)\|[代码](https://github.com/pc-inno/ICA_MM_deepsearch) |
| EMNLP<br><sup>2026</sup> | <sup>`PAGE`</sup> | PAGE: Progress-Aware Reinforcement Learning with Hierarchical Advantage for Long-Horizon GUI Agents <br> <sup><sub>*Qingliang Zhang, Yongqian Sun, Yuanhong Cai, Xiaohui Nie, JiaJu Wang, Yu Luo, Jiamin Jiang, Zhekang Chen, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.915/)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`GUI-PRA`</sup> | GUI-PRA: Process Reward Agents for GUI Tasks `移动端` <br> <sup><sub>*Tao Xiong, Xueyu Hu, Yurun Chen, Yuhang Liu, Changqiao Wu, Pengzhi Gao, Wei Liu, Jian Luan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.23263)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`DART`</sup> | Fully Decoupled Reinforcement Learning with Adaptive Data Curation for GUI Agents `桌面` <br> <sup><sub>*Pengxiang Li, Zechenhu, Zirui Shang, Jingrong Wu, Yang Liu, Hui Liu, Zhi Gao, Chenrui Shi, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.1654/)\|[项目主页](https://dart-gui-anonymous.github.io) |
| AAAI<br><sup>2026</sup> | <sup>`GUI-G²`</sup> | GUI-G$^2$: Gaussian Reward Modeling for GUI Grounding `定位` <br> <sup><sub>*Fei Tang, Zhangxuan Gu, Zhengxi Lu, Xuyang Liu, Shuheng Shen, Changhua Meng, Wen Wang, Wenqi Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.15846)\|[代码](https://github.com/zju-real/GUI-G2) |
| AAAI<br><sup>2026</sup> | <sup>`UI-R1`</sup> | UI-R1: Enhancing Efficient Action Prediction of GUI Agents by Reinforcement Learning `移动端` <br> <sup><sub>*Zhengxi Lu, Yuxiang Chai, Yaxuan Guo, Xi Yin, Liang Liu, Hao Wang, Han Xiao, Shuai Ren, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2503.21620)\|[代码](https://github.com/lll6gg/UI-R1) |
| COLM<br><sup>2026</sup> | <sup>`Universal Verifier`</sup> | The Art of Building Verifiers for Computer Use Agents `Web` <sub>![CUAVerifierBench](https://img.shields.io/badge/CUAVerifierBench-grey)</sub> <br> <sup><sub>*Corby Rosset, Pratyusha Sharma, Andrew Zhao, Miguel Gonzalez Fernandez, Ahmed H Awadallah*</sub></sup> | [论文](https://arxiv.org/abs/2604.06240)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`SOLAR-RL`</sup> | SOLAR-RL: Semi-Online Long-horizon Assignment Reinforcement Learning `移动端` <br> <sup><sub>*Jichao Wang, Liuyang Bian, Yufeng Zhou, Han Xiao, Yue Pan, Guozhi Wang, Hao Wang, Zhaoxiong Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.22558)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`STEP`</sup> | STEP: Success-Rate-Aware Trajectory-Efficient Policy Optimization `跨平台` <br> <sup><sub>*Yuhan Chen, Yuxuan Liu, Long Zhang, Pengzhi Gao, Jian Luan, Wei Liu*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1532/)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`--`</sup> | When and What to Teach: Budget-Aware Online Adaptation for Web Agents `Web` <br> <sup><sub>*Jianwei Zhang, Sihan Cao, Pengcheng Zheng, Ya Wen, Pei Ke, Kuien Liu, Shen Gao, Wei Dong, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.05513)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`SGCD`</sup> | Skill-Guided Continuation Distillation for GUI Agents `桌面` <br> <sup><sub>*Zhimin Fan, Hongwei Yu, Yeqing Shen, Haolong Yan, Guozhen Peng, Tianhao Peng, Yudong Zhang, Xiaowen Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.18890)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`HIVIG`</sup> | A History-Aware Visually Grounded Critic for Computer Use Agents `桌面` <br> <sup><sub>*Jaewoo Lee, Zaid Khan, Archiki Prasad, Justin Chen, Supriyo Chakraborty, Kartik Balasubramaniam, Sambit Sahu, Elias Stengel-Eskin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.11078)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`VeriCUA`</sup> | VeriCUA: Learning Proactive Verification for Reliable GUI Agent Rewards `跨平台` <br> <sup><sub>*Zhizhou Wang, Yaxi Lu, Zhong Zhang, Zikun Hu, Xin Cong, Yankai Lin, Fangming Liu*</sub></sup> | [论文](https://arxiv.org/abs/2610.26469)\|[代码](https://github.com/Jeffjeno/VeriCUA) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-SD-v2`</sup> | Learn How to Act from Your Own Interactions: On-Policy Self-Distillation for GUI Agents `跨平台` <br> <sup><sub>*Yan Zhang, Daiqing Wu, Huawen Shen, Liang Li, Gang Cao, Zhi Gong, Wei Dai, Xiaode Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.27307)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`OSReward`</sup> | OSReward: Instituting Standardized Evaluation for Cross-Platform Computer-Use Reward Models `跨平台` <sub>![OSReward](https://img.shields.io/badge/OSReward-grey)</sub> <br> <sup><sub>*Qiushi Sun, Kanzhi Cheng, Yian Wang, Bowen Yang, Hang Yan, Liheng Chen, Fangzhi Xu, Zichen Ding, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.28609)\|[代码](https://github.com/OS-Copilot/OSReward) |
| arXiv<br><sup>2026</sup> | <sup>`SeekJudge`</sup> | SeekJudge: A Practical Reward Framework for Reinforcement Learning in Computer-Use Agents `桌面` <br> <sup><sub>*Yang Wan, Zhenhao Zhang, Jierui Wang, Xiangxin Zhou, Linchao Zhu*</sub></sup> | [论文](https://arxiv.org/abs/2607.23263)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`SCALECUA`</sup> | SCALECUA: Scaling Computer Use Agents with Verifiable Task Synthesis and Efficient Online RL `桌面` <br> <sup><sub>*Bowen Lv, Xiao Liu, Yanyu Ren, Hanyu Lai, Bohao Jing, Hanchen Zhang, Yanxiao Zhao, Shuntian Yao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.11185)\|[代码](https://github.com/THUDM/SCALE-CUA) |
| arXiv<br><sup>2026</sup> | <sup>`AsyncWebRL`</sup> | AsyncWebRL: Efficient Asynchronous Reinforcement Learning for Multi-Step Visual Web Agents `Web` <br> <sup><sub>*Hao Bai, Rui Yang, Chenlu Ye, Spencer Whitehead, Aviral Kumar, Tong Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2606.05597)\|[代码](https://github.com/microsoft/webgym) |
| arXiv<br><sup>2026</sup> | <sup>`OpenWebRL`</sup> | OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning for Visual Web Agents `Web` <br> <sup><sub>*Rui Yang, Qianhui Wu, Yuxi Chen, Hao Bai, Wenlin Yao, Hao Cheng, Baolin Peng, Huan Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.02031)\|[代码](https://github.com/OpenWebRL/OpenWebRL) |
| arXiv<br><sup>2026</sup> | <sup>`PRO-CUA`</sup> | PRO-CUA: Process-Reward Optimization for Computer Use Agents `桌面` <br> <sup><sub>*Yifei He, Rui Yang, Hao Bai, Tong Zhang, Han Zhao*</sub></sup> | [论文](https://arxiv.org/abs/2605.29119)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Copilot`</sup> | UI-Copilot: Advancing Long-Horizon GUI Automation via Tool-Integrated Policy Optimization `桌面` <br> <sup><sub>*Zhengxi Lu, Fei Tang, Guangyi Liu, Kaitao Song, Xu Tan, Jin Ma, Wenqi Zhang, Weiming Lu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.13822)\|[代码](https://github.com/ZJU-REAL/UI-Copilot) |
| arXiv<br><sup>2026</sup> | <sup>`Android Coach`</sup> | Android Coach: Improve Online Agentic Training Efficiency with Single State Multiple Actions `移动端` <br> <sup><sub>*Guo Gan, Yuxuan Ding, Cong Chen, Yuwei Ren, Yin Huang, Hong Zhou*</sub></sup> | [论文](https://arxiv.org/abs/2604.07277)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Voyager`</sup> | UI-Voyager: A Self-Evolving GUI Agent Learning via Failed Experience `移动端` <br> <sup><sub>*Zichuan Lin, Feiyu Liu, Yijun Yang, Jiafei Lyu, Yiming Gao, Yicheng Liu, Zhicong Lu, Yangbin Yu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.24533)\|[代码](https://github.com/ui-voyager/UI-Voyager) |
| arXiv<br><sup>2026</sup> | <sup>`OS-Themis`</sup> | OS-Themis: A Scalable Critic Framework for Generalist GUI Rewards `跨平台` <br> <sup><sub>*Zehao Li, Zhenyu Wu, Yibo Zhao, Bowen Yang, Jingjing Xie, Zhaoyang Liu, Zhoumianze Liu, Kaiming Jin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.19191)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`ExeVRM`</sup> | Video-Based Reward Modeling for Computer-Use Agents `桌面` <sub>![ExeVR-53k](https://img.shields.io/badge/ExeVR--53k-grey)</sub> <br> <sup><sub>*Linxin Song, Jieyu Zhang, Huanxin Sheng, Taiwei Shi, Gupta Rahul, Yang Liu, Ranjay Krishna, Jian Kang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.10178)\|[代码](https://github.com/limenlp/ExeVRM) |
| arXiv<br><sup>2026</sup> | <sup>`AndroidWorld-Gen`</sup> | How Far Does Online RL Generalize in Mobile GUI Agents? A Controlled Study with AndroidWorld-Generalization `移动端` <sub>![AndroidWorld-Generalization](https://img.shields.io/badge/AndroidWorld--Generalization-grey)</sub> <br> <sup><sub>*Li Gu, Zihuan Jiang, Zhixiang Chi, Huan Liu, Ziqiang Wang, Yuanhao Yu, Linqiang Guo, Yang Wang*</sub></sup> | [论文](https://arxiv.org/abs/2603.07432)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`CGL`</sup> | CGL: Advancing Continual GUI Learning via Reinforcement Fine-Tuning `移动端` <br> <sup><sub>*Zhenquan Yao, Zitong Huang, Yihan Zeng, Jianhua Han, Hang Xu, Chun-Mei Feng, Jianwei Ma, Wangmeng Zuo*</sub></sup> | [论文](https://arxiv.org/abs/2603.02951)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Mem`</sup> | UI-Mem: Self-Evolving Experience Memory for Online Reinforcement Learning in Mobile GUI Agents `移动端` <br> <sup><sub>*Han Xiao, Guozhi Wang, Hao Wang, Shilong Liu, Yuxiang Chai, Yue Pan, Yufeng Zhou, Xiaoxin Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.05832)\|[项目主页](https://ui-mem.github.io) |
| arXiv<br><sup>2026</sup> | <sup>`RLAnything`</sup> | RLAnything: Forge Environment, Policy, and Reward Model in Completely Dynamic RL System `跨平台` <br> <sup><sub>*Yinjie Wang, Tianbao Xie, Ke Shen, Mengdi Wang, Ling Yang*</sub></sup> | [论文](https://arxiv.org/abs/2602.02488)\|[代码](https://github.com/Gen-Verse/Open-AgentRL) |
| arXiv<br><sup>2026</sup> | <sup>`VAGEN`</sup> | Agentic Reward Modeling: Verifying GUI Agent via Progressive Trajectory-Grounded Interaction `跨平台` <br> <sup><sub>*Chaoqun Cui, Jing Huang, Shijing Wang, Liming Zheng, Qingchao Kong, Zhixiong Zeng*</sub></sup> | [论文](https://arxiv.org/abs/2602.00575)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`Continual GUI Agents`</sup> | Continual GUI Agents `跨平台` <br> <sup><sub>*Ziwei Liu, Borui Kang, Hangjie Yuan, Zixiang Zhao, Wei Li, Yifan Zhu, Tao Feng*</sub></sup> | [论文](https://arxiv.org/abs/2601.20732)\|[代码](https://github.com/xavierliu34/GUI-AiF) |
| arXiv<br><sup>2026</sup> | <sup>`MagicGUI-RMS`</sup> | MagicGUI-RMS: A Multi-Agent Reward Model System for Self-Evolving GUI Agents via Automated Feedback Reflux `移动端` <br> <sup><sub>*Zecheng Li, Zhihui Cao, Wenke Huang, Yudong Zhang, Keying Qi, Rui Wang, Zeyu Zheng, Jian Zhao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.13060)\|代码 |

</details>

<details>
<summary><h3>2025</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`UI-Genie`</sup> | UI-Genie: A Self-Improving Approach for Iteratively Boosting MLLM-based Mobile GUI Agents `移动端` <br> <sup><sub>*Han Xiao, Guozhi Wang, Yuxiang Chai, Zimu Lu, Weifeng Lin, Hao He, Lue Fan, Liuyang Bian, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2505.21496)\|[代码](https://github.com/Euphoria16/UI-Genie) |
| NeurIPS<br><sup>2025</sup> | <sup>`GUI-G1`</sup> | GUI-G1: Understanding R1-Zero-Like Training for Visual Grounding in GUI Agents `定位` <br> <sup><sub>*Yuqi Zhou, Sunhao Dai, Shuai Wang, Kaiwen Zhou, Qinglin Jia, Jun Xu*</sub></sup> | [论文](https://arxiv.org/abs/2505.15810)\|[代码](https://github.com/Yuqi-Zhou/GUI-G1) |
| NeurIPS<br><sup>2025</sup> | <sup>`SE-GUI`</sup> | Enhancing Visual Grounding for GUI Agents via Self-Evolutionary Reinforcement Learning `定位` <br> <sup><sub>*Xinbin Yuan, Jian Zhang, Kaixin Li, Zhuoxuan Cai, Lujian Yao, Jie Chen, Enguang Wang, Qibin Hou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2505.12370)\|[代码](https://github.com/YXB-NKU/SE-GUI) |
| ICLR<br><sup>2025</sup> | <sup>`WebRL`</sup> | WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning `Web` <br> <sup><sub>*Zehan Qi, Xiao Liu, Iat Long Iong, Hanyu Lai, Xueqiao Sun, Wenyi Zhao, Yu Yang, Xinyue Yang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2411.02337)\|[代码](https://github.com/THUDM/WebRL) |
| ICLR<br><sup>2025</sup> | <sup>`DistRL`</sup> | DistRL: An Asynchronous Distributed Reinforcement Learning Framework for On-Device Control Agents `移动端` <br> <sup><sub>*Taiyi Wang, Zhihao Wu, Jianheng Liu, Jianye Hao, Jun Wang, Kun Shao*</sub></sup> | [论文](https://arxiv.org/abs/2410.14803)\|代码 |
| arXiv<br><sup>2025</sup> | <sup>`MobileGUI-RL`</sup> | MobileGUI-RL: Advancing Mobile GUI Agent through Reinforcement Learning in Online Environment `移动端` <br> <sup><sub>*Yucheng Shi, Wenhao Yu, Zaitang Li, Yonglin Wang, Hongming Zhang, Ninghao Liu, Haitao Mi, Dong Yu*</sub></sup> | [论文](https://arxiv.org/abs/2507.05720)\|代码 |
| arXiv<br><sup>2025</sup> | <sup>`GUI-Reflection`</sup> | GUI-Reflection: Empowering Multimodal GUI Models with Self-Reflection Behavior `移动端` <br> <sup><sub>*Penghao Wu, Shengnan Ma, Bo Wang, Jiaheng Yu, Lewei Lu, Ziwei Liu*</sub></sup> | [论文](https://arxiv.org/abs/2506.08012)\|[代码](https://github.com/penghao-wu/GUI_Reflection) |
| arXiv<br><sup>2025</sup> | <sup>`ZeroGUI`</sup> | ZeroGUI: Automating Online GUI Learning at Zero Human Cost `桌面/移动端` <br> <sup><sub>*Chenyu Yang, Shiqian Su, Shi Liu, Xuan Dong, Yue Yu, Weijie Su, Xuehui Wang, Zhaoyang Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2505.23762)\|[代码](https://github.com/OpenGVLab/ZeroGUI) |
| arXiv<br><sup>2025</sup> | <sup>`ARPO`</sup> | ARPO:End-to-End Policy Optimization for GUI Agents with Experience Replay `桌面` <br> <sup><sub>*Fanbin Lu, Zhisheng Zhong, Shu Liu, Chi-Wing Fu, Jiaya Jia*</sub></sup> | [论文](https://arxiv.org/abs/2505.16282)\|[代码](https://github.com/dvlab-research/ARPO) |
| arXiv<br><sup>2025</sup> | <sup>`InfiGUI-R1`</sup> | InfiGUI-R1: Advancing Multimodal GUI Agents from Reactive Actors to Deliberative Reasoners `跨平台` <br> <sup><sub>*Yuhang Liu, Pengxiang Li, Congkai Xie, Xavier Hu, Xiaotian Han, Shengyu Zhang, Hongxia Yang, Fei Wu*</sub></sup> | [论文](https://arxiv.org/abs/2504.14239)\|[代码](https://github.com/Reallm-Labs/InfiGUI-R1) |
| arXiv<br><sup>2025</sup> | <sup>`GUI-R1`</sup> | GUI-R1 : A Generalist R1-Style Vision-Language Action Model For GUI Agents `跨平台` <br> <sup><sub>*Run Luo, Lu Wang, Wanwei He, Longze Chen, Jiaming Li, Xiaobo Xia*</sub></sup> | [论文](https://arxiv.org/abs/2504.10458)\|[代码](https://github.com/ritzz-ai/GUI-R1) |
| arXiv<br><sup>2025</sup> | <sup>`Digi-Q`</sup> | Digi-Q: Learning Q-Value Functions for Training Device-Control Agents `移动端` <br> <sup><sub>*Hao Bai, Yifei Zhou, Li Erran Li, Sergey Levine, Aviral Kumar*</sub></sup> | [论文](https://arxiv.org/abs/2502.15760)\|[代码](https://github.com/DigiRL-agent/digiq) |

</details>

<details>
<summary><h3>2024</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2024</sup> | <sup>`DigiRL`</sup> | DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning `移动端` <br> <sup><sub>*Hao Bai, Yifei Zhou, Mert Cemri, Jiayi Pan, Alane Suhr, Sergey Levine, Aviral Kumar*</sub></sup> | [论文](https://arxiv.org/abs/2406.11896)\|[代码](https://github.com/DigiRL-agent/digirl) |
| arXiv<br><sup>2024</sup> | <sup>`Agent Q`</sup> | Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents `Web` <br> <sup><sub>*Pranav Putta, Edmund Mills, Naman Garg, Sumeet Motwani, Chelsea Finn, Divyansh Garg, Rafael Rafailov*</sub></sup> | [论文](https://arxiv.org/abs/2408.07199)\|代码 |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="data-synthesis">🧪 数据与轨迹合成</h2></summary>

> 扩展 GUI 智能体的训练数据与环境：探索、教程 / 视频回放、逆向任务合成与可验证环境合成。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((数据与环境))
    教程与视频挖掘
      AgentTrek
      TongUI
      Watch & Learn
      Video2GUI
      T2T
      Demo2Tutorial
    探索与逆向合成
      OS-Genesis
      Explorer
      NNetNav
      Learn-by-Interact
      M²-Miner
    任务生成
      AgentSynth
      GTA
      HATS
      SynthAgent
      Synatra
    可验证环境合成
      InfiniteWeb
      AutoWebWorld
      ScaleWoB
      GUI-GENESIS
      UI-Oceanus
      Imagine to Act
    训练环境与沙箱
      WebGym
      CUA-Gym
      OpenComputer
      Gym-Anything
      SoftwareGym
      MAI-Gym
    人类示范与数据集
      PC Agent-E
      CUA-Suite
      WebChain
      GUICourse
      InSTA
    鲁棒性与特殊技能
      GUI-RobustEval
      SwipeGen
      ReCAP
      Weasel
      SEE · TreeCUA
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2026</sup> | <sup>`TES`</sup> | From Click Imitation to Transition Equivalence: Rethinking Supervision for GUI Agents <br> <sup><sub>*Zhiming Lin, Tianxiang Xu, Zizhao Zhang, Yixue Liu, Yumeng Ma, Yihao Zhong, ShaoYan He, Chen Rongru, et al.*</sub></sup> | [论文](https://openreview.net/forum?id=Rlg9EOIVJF)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`GUI-RobustEval`</sup> | Recovering Policy-Induced Errors: Benchmarking and Trajectory Synthesis for Robust GUI Agents `移动端` <sub>![GUI-RobustEval](https://img.shields.io/badge/GUI--RobustEval-grey)</sub> <br> <sup><sub>*Tianpeng Bu, Xin Liu, Qihua Chen, Hao Jiang, Shurui Li, Hongtao Duan, Lu Jiang, Lulu Hu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.29447)\|[代码](https://github.com/AlibabaResearch/RoTS) |
| ICML<br><sup>2026</sup> | <sup>`Weasel`</sup> | Weasel: Out-of-Domain Generalization for Web Agents via Importance-Diversity Data Selection `Web` <br> <sup><sub>*Fatemeh Pesaran Zadeh, Seyeon Choi, Xing Han Lù, Siva Reddy, Gunhee Kim*</sub></sup> | [论文](https://arxiv.org/abs/2605.20291)\|[代码](https://github.com/fatemehpesaran310/weasel) |
| ICML<br><sup>2026</sup> | <sup>`Video2GUI`</sup> | Video2GUI: Synthesizing Large-Scale Interaction Trajectories for Generalized GUI Agent Pretraining `跨平台` <br> <sup><sub>*Weimin Xiong, Shuhao Gu, Bowen Ye, Zihao Yue, Lei Li, Feifan Song, Sujian Li, Hao Tian*</sub></sup> | [论文](https://arxiv.org/abs/2605.14747)\|[代码](https://github.com/WeiminXiong/Video2GUI) |
| ICML<br><sup>2026</sup> | <sup>`ReCAP`</sup> | CAPTCHA Solving for Native GUI Agents: Automated Reasoning-Action Data Generation and Self-Corrective Training `Web` <br> <sup><sub>*Yuxi Chen, Haoyu Zhai, Chenkai Wang, Rui Yang, Lingming Zhang, Gang Wang, Huan Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2603.23559)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`VeriEnv`</sup> | Safe and Scalable Web Agent Learning via Recreated Websites `Web` <br> <sup><sub>*Hyungjoo Chae, Jungsoo Park, Alan Ritter*</sub></sup> | [论文](https://arxiv.org/abs/2603.10505)\|代码 |
| ICLR<br><sup>2026</sup> | <sup>`M²-Miner`</sup> | M²-Miner: Multi-Agent Enhanced MCTS for Mobile GUI Agent Data Mining `移动端` <br> <sup><sub>*Rui Lv, Juncheng Mo, Tianyi Chu, Chen Rao, Hongyi Jing, Jiajie Teng, Jiafu Chen, Shiqi Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.05429)\|代码 |
| ICLR<br><sup>2026</sup> | <sup>`AgentSynth`</sup> | AgentSynth: Scalable Task Generation for Generalist Computer-Use Agents `桌面` <sub>![AgentSynth](https://img.shields.io/badge/AgentSynth-grey)</sub> <br> <sup><sub>*Jingxu Xie, Dylan Xu, Xuandong Zhao, Dawn Song*</sub></sup> | [论文](https://arxiv.org/abs/2506.14205)\|[代码](https://github.com/sunblaze-ucb/agentsynth) |
| ICLR<br><sup>2026</sup> | <sup>`PC Agent-E`</sup> | Efficient Agent Training for Computer Use `桌面` <br> <sup><sub>*Yanheng He, Jiahe Jin, Pengfei Liu*</sub></sup> | [论文](https://arxiv.org/abs/2505.13909)\|[代码](https://github.com/GAIR-NLP/PC-Agent-E) |
| CVPR<br><sup>2026</sup> | <sup>`Demo2Tutorial`</sup> | Demo2Tutorial: From Human Experience to Multimodal Software Tutorials `桌面` <br> <sup><sub>*Zechen Bai, Zhiheng Chen, Yiqi Lin, Kevin Qinghong Lin, Difei Gao, Xiangwu Guo, Xin Wang, Mike Zheng Shou*</sub></sup> | [论文](https://arxiv.org/abs/2606.03951)\|[代码](https://github.com/showlab/Demo2Tutorial) |
| CVPR<br><sup>2026</sup> | <sup>`HATS`</sup> | HATS: Hardness-Aware Trajectory Synthesis for GUI Agents `跨平台` <br> <sup><sub>*Rui Shao, Ruize Gao, Bin Xie, Yixing Li, Kaiwen Zhou, Shuai Wang, Weili Guan, Gongwei Chen*</sub></sup> | [论文](https://arxiv.org/abs/2603.12138)\|代码 |
| CVPR<br><sup>2026</sup> | <sup>`Watch & Learn`</sup> | Watch and Learn: Learning to Use Computers from Online Videos `桌面` <br> <sup><sub>*Chan Hee Song, Yiwen Song, Palash Goyal, Yu Su, Oriana Riva, Hamid Palangi, Tomas Pfister*</sub></sup> | [论文](https://arxiv.org/abs/2510.04673)\|[项目主页](https://chanh.ee/wandl/) |
| ECCV<br><sup>2026</sup> | <sup>`EE-MCP`</sup> | Self-Evolving MCP-GUI Agents via Automated Environment Generation and Experience Learning `桌面` <br> <sup><sub>*Tiantian He, Yihang Chen, Keyue Jiang, Ka Lee, Kaiwen Zhou, Kun Shao, Shuai Wang*</sub></sup> | [论文](https://arxiv.org/abs/2604.09815)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`GTA`</sup> | GTA: Generating Long-Horizon Tasks for Web Agents at Scale `Web` <br> <sup><sub>*Tenghao Huang, Kung-Hsiang Huang, Prafulla Kumar Choubey, Yilun Zhou, Muhao Chen, Jonathan May, Chien-Sheng Wu*</sub></sup> | [论文](https://arxiv.org/abs/2605.29218)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`InfiniteWeb`</sup> | InfiniteWeb: Scalable Web Environment Synthesis for GUI Agent Training `Web` <br> <sup><sub>*Ziyun Zhang, Zezhou Wang, Xiaoyi Zhang, Zongyu Guo, Jiahao Li, Bin Li, Yan Lu*</sub></sup> | [论文](https://arxiv.org/abs/2601.04126)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`SynthAgent`</sup> | SynthAgent: Adapting Web Agents with Synthetic Supervision `Web` <br> <sup><sub>*Zhaoyang Wang, Yiming Liang, Xuchao Zhang, Qianhui Wu, Siwei Han, Anson Bastos, Rujia Wang, Chetan Bansal, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2511.06101)\|[代码](https://github.com/aiming-lab/SynthAgent) |
| ACL<br><sup>2026</sup> | <sup>`WebSTAR`</sup> | WebSTAR: Scalable Data Synthesis for Computer Use Agents with Step-Level Filtering `Web` <sub>![WebSTAR](https://img.shields.io/badge/WebSTAR-grey)</sub> <br> <sup><sub>*Yifei He, Pranit Chawla, Yaser Souri, Subhojit Som, Xia Song*</sub></sup> | [论文](https://arxiv.org/abs/2512.10962)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`Anchor`</sup> | Anchor: Branch-Point Data Generation for GUI Agents `桌面` <br> <sup><sub>*Jinbiao Wei, Yilun Zhao, Kangqi Ni, Arman Cohan*</sub></sup> | [论文](https://arxiv.org/abs/2602.07153)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`WebSynthesis`</sup> | WebSynthesis: World Model-Guided Monte Carlo Tree Search for Efficient WebAgent Trajectory Synthesis `Web` <br> <sup><sub>*Yifei Gao, Junhong Ye, Yifan Yang, Jiaqi Wang, Yi Zhang, Zhang Ruichen, Jitao Sang*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1157/)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`C-World`</sup> | C-World: A Computer Use Agent Environment Creator `桌面` <br> <sup><sub>*Ziqiao Xi, Shuang Liang, Qi Liu, Jiaqing Zhang, Letian Peng, Fang Nan, Meshal Nayim, Tianhui Zhang, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.2001/)\|[项目主页](https://ziqiao-git.github.io/C-World) |
| EMNLP<br><sup>2026</sup> | <sup>`TMI`</sup> | Inducing Task Models from Computer-Use Traces `桌面` <br> <sup><sub>*Yucheng Jiang, Zora Zhiruo Wang, Ruishi Chen, Diyi Yang*</sub></sup> | [论文](https://arxiv.org/abs/2608.20319)\|代码 |
| AAAI<br><sup>2026</sup> | <sup>`TongUI`</sup> | TongUI: Internet-Scale Trajectories from Multimodal Web Tutorials for Generalized GUI Agents `跨平台` <br> <sup><sub>*Bofei Zhang, Zirui Shang, Zhi Gao, Wang Zhang, Rui Xie, Xiaojian Ma, Tao Yuan, Xinxiao Wu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2504.12679)\|[代码](https://github.com/TongUI-agent/TongUI-agent) |
| IJCAI<br><sup>2026</sup> | <sup>`GUI-ReWalk`</sup> | GUI-ReWalk: Massive Data Generation for GUI Agent via Stochastic Exploration and Intent-Aware Reasoning <br> <sup><sub>*Taoran Lu, Minghao Liu, Musen Lin, Lichen Yuan, Yuhao Chao, Yiwei Liu, Haonan Xu, Rui Pan, et al.*</sub></sup> | [论文](https://www.ijcai.org/proceedings/2026/27)\|代码 |
| ACM MM<br><sup>2026</sup> | <sup>`SEE`</sup> | SEE: Structure-aware Exploring & Exploiting for Long-horizon GUI Agent Trajectory Synthesis `跨平台` <br> <sup><sub>*Zhuohang Fan, Beichen Zhang, Yuanfa Li, Changqiao Wu, Wei Liu, Jian Luan, Weigang Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2607.18046)\|代码 |
| ACM MM<br><sup>2026</sup> | <sup>`SwipeGen`</sup> | SwipeGen: Bridging the Execution Gap in GUI Agents via Human-like Swipe Synthesis `移动端` <br> <sup><sub>*Xuan Wang, Siyuan Su, Quantong Fu, Yongxiang Hu, Yangfan Zhou*</sub></sup> | [论文](https://arxiv.org/abs/2601.18305)\|[代码](https://github.com/TSKGHS17/SwipeGen) |
| ACL Findings<br><sup>2026</sup> | <sup>`Triton`</sup> | From Imitation to Discrimination: Progressive Curriculum Learning for Robust Web Navigation `Web` <sub>![Triton](https://img.shields.io/badge/Triton-grey)</sub> <br> <sup><sub>*Peng Chuang, Wei Zhang, Renshuai Tao, Xinhao Zhang, Jian Yang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.356/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`DaMo`</sup> | DaMo: Data Mixing Optimizer in Fine-tuning Multimodal LLMs for Mobile Phone Agents `移动端` <sub>![PhoneAgentBench](https://img.shields.io/badge/PhoneAgentBench-grey)</sub> <br> <sup><sub>*Kai Shi, Jun Yang, Ni Yang, Binqiang Pan, Qingsong Xie, Zhangchao, Zhenyu Yang, Tianhuang Su, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1439/)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`T2T`</sup> | T2T Technical Report: Synthesizing GUI Agent Trajectories at Scale from Video Tutorials `跨平台` <br> <sup><sub>*Qingsong Xie, Yanlin Fei, Nazhou Liu, Jiacheng Tang, Madalina Ciobanu, Navan Preet Singh, Qingqing Mao, Ritankar Das*</sub></sup> | [论文](https://arxiv.org/abs/2611.18715)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`MAI-Gym`</sup> | MAI-Gym: An Open All-in-One Platform for GUI Agent Evaluation and RL Training across Mobile and Computer Environments `桌面/移动端` <br> <sup><sub>*Panrong Tong, Quyu Kong, Pengxiang Li, Tianyu Xia, Hanzhang Zhou, Lei Wang, Chenglin Cai, Long Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.20939)\|[代码](https://github.com/Tongyi-MAI/MAI-Gym) |
| arXiv<br><sup>2026</sup> | <sup>`SoftwareGym`</sup> | SoftwareGym: Scaling Computer-Use Agent Training with Diverse Synthesized Software Environments `桌面` <br> <sup><sub>*Tian Jin, Wenhao Wang, Jing Kang, Haoting Shi, Rui Ye, Yijun Lu, Siheng Chen*</sub></sup> | [论文](https://arxiv.org/abs/2610.12611)\|[代码](https://github.com/MrKiing-Jin/SoftwareGym) |
| arXiv<br><sup>2026</sup> | <sup>`Imagine to Act`</sup> | Imagine to Act: High-Fidelity Data Synthesis via Image Editing World Model for Scalable GUI Agent Training `移动端` <br> <sup><sub>*Yongxin Ning, Runliang Niu, Qianli Xing, Zhiyi Duan, Qingzu He, Pan Wang, Qi Wang*</sub></sup> | [论文](https://arxiv.org/abs/2610.05861)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Gym`</sup> | CUA-Gym: Scaling Verifiable Training Environments and Tasks for Computer-Use Agents `桌面` <br> <sup><sub>*Bowen Wang, Dunjie Lu, Junli Wang, Tianyi Bai, Shixuan Liu, Zhipeng Zhang, Haiquan Wang, Hao Hu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.25624)\|[代码](https://github.com/xlang-ai/CUA-Gym) |
| arXiv<br><sup>2026</sup> | <sup>`ScaleWoB`</sup> | ScaleWoB: Guiding GUI Agents with Coding Agents via Large-Scale Environmental Synthesis `Web` <br> <sup><sub>*Guohong Liu, Jialei Ye, Pengzhi Gao, Wei Liu, Jian Luan, Yunxin Liu, Yuanchun Li*</sub></sup> | [论文](https://arxiv.org/abs/2605.25160)\|[项目主页](https://scalewob.github.io) |
| arXiv<br><sup>2026</sup> | <sup>`OpenComputer`</sup> | OpenComputer: Verifiable Software Worlds for Computer-Use Agents `桌面` <br> <sup><sub>*Jinbiao Wei, Qianran Ma, Yilun Zhao, Xiao Zhou, Kangqi Ni, Guo Gan, Arman Cohan*</sub></sup> | [论文](https://arxiv.org/abs/2605.19769)\|[代码](https://github.com/echo0715/OpenComputer) |
| arXiv<br><sup>2026</sup> | <sup>`OpenMobile`</sup> | OpenMobile: Building Open Mobile Agents with Task and Trajectory Synthesis `移动端` <br> <sup><sub>*Kanzhi Cheng, Zehao Li, Zheng Ma, Nuo Chen, Jialin Cao, Qiushi Sun, Zichen Ding, Fangzhi Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.15093)\|[代码](https://github.com/njucckevin/OpenMobile-Code) |
| arXiv<br><sup>2026</sup> | <sup>`Gym-Anything`</sup> | Gym-Anything: Turn any Software into an Agent Environment `桌面` <br> <sup><sub>*Pranjal Aggarwal, Graham Neubig, Sean Welleck*</sub></sup> | [论文](https://arxiv.org/abs/2604.06126)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`UI-Oceanus`</sup> | UI-Oceanus: Scaling GUI Agents with Synthetic Environmental Dynamics `跨平台` <br> <sup><sub>*Mengzhou Wu, Yuzhe Guo, Yuan Cao, Haochuan Lu, Songhe Zhu, Pingzhe Qu, Xin Chen, Kang Qin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.02345)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`CUA-Suite`</sup> | CUA-Suite: Massive Human-annotated Video Demonstrations for Computer-Use Agents `桌面` <sub>![CUA-Suite](https://img.shields.io/badge/CUA--Suite-grey)</sub> <br> <sup><sub>*Xiangru Jian, Shravan Nayak, Kevin Qinghong Lin, Aarash Feizi, Kaixin Li, Patrice Bechard, Spandana Gella, Sai Rajeswar*</sub></sup> | [论文](https://arxiv.org/abs/2603.24440)\|[项目主页](https://cua-suite.github.io/) |
| arXiv<br><sup>2026</sup> | <sup>`WebChain`</sup> | WebChain: A Large-Scale Human-Annotated Dataset of Real-World Web Interaction Traces `Web` <sub>![WebChain](https://img.shields.io/badge/WebChain-grey)</sub> <br> <sup><sub>*Sicheng Fan, Rui Wan, Yifei Leng, Gaoning Liang, Li Ling, Yanyi Shang, Dehan Kong*</sub></sup> | [论文](https://arxiv.org/abs/2603.05295)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`AutoWebWorld`</sup> | AutoWebWorld: Synthesizing Infinite Verifiable Web Environments via Finite State Machines `Web` <br> <sup><sub>*Yifan Wu, Yiran Peng, Yiyu Chen, Jianhao Ruan, Zijie Zhuang, Cheng Yang, Jiayi Zhang, Man Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.14296)\|[项目主页](https://evanwu1125.github.io/AWW_homepage/) |
| arXiv<br><sup>2026</sup> | <sup>`GUI-GENESIS`</sup> | GUI-GENESIS: Automated Synthesis of Efficient Environments with Verifiable Rewards for GUI Agent Post-Training `跨平台` <br> <sup><sub>*Yuan Cao, Dezhi Ran, Mengzhou Wu, Yuzhe Guo, Xin Chen, Ang Li, Gang Cao, Gong Zhi, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.14093)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`TreeCUA`</sup> | TreeCUA: Efficiently Scaling GUI Automation with Tree-Structured Verifiable Evolution `桌面` <br> <sup><sub>*Deyang Jiang, Jing Huang, Xuanle Zhao, Lei Chen, Liming Zheng, Fanfan Liu, Haibo Qiu, Peng Shi, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.09662)\|[代码](https://github.com/UITron-hub/TreeCUA) |
| arXiv<br><sup>2026</sup> | <sup>`WebGym`</sup> | WebGym: Scaling Training Environments for Visual Web Agents with Realistic Tasks `Web` <br> <sup><sub>*Hao Bai, Alexey Taymanov, Tong Zhang, Aviral Kumar, Spencer Whitehead*</sub></sup> | [论文](https://arxiv.org/abs/2601.02439)\|[项目主页](https://webgym-website.github.io/webgym.github.io/) |

</details>

<details>
<summary><h3>2025 及更早</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| ICLR<br><sup>2025</sup> | <sup>`Learn-by-Interact`</sup> | Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments `跨平台` <br> <sup><sub>*Hongjin Su, Ruoxi Sun, Jinsung Yoon, Pengcheng Yin, Tao Yu, Sercan Ö. Arık*</sub></sup> | [论文](https://arxiv.org/abs/2501.10893)\|代码 |
| ICLR<br><sup>2025</sup> | <sup>`AgentTrek`</sup> | AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials `Web` <br> <sup><sub>*Yiheng Xu, Dunjie Lu, Zhennan Shen, Junli Wang, Zekun Wang, Yuchen Mao, Caiming Xiong, Tao Yu*</sub></sup> | [论文](https://arxiv.org/abs/2412.09605)\|[代码](https://github.com/xlang-ai/AgentTrek) |
| ACL<br><sup>2025</sup> | <sup>`OS-Genesis`</sup> | OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis `Web/移动端` <br> <sup><sub>*Qiushi Sun, Kanzhi Cheng, Zichen Ding, Chuanyang Jin, Yian Wang, Fangzhi Xu, Zhenyu Wu, Chengyou Jia, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.19723)\|[代码](https://github.com/OS-Copilot/OS-Genesis) |
| ACL<br><sup>2025</sup> | <sup>`GUICourse`</sup> | GUICourse: From General Vision Language Models to Versatile GUI Agents `跨平台` <sub>![GUIAct](https://img.shields.io/badge/GUIAct-grey)</sub> <br> <sup><sub>*Wentong Chen, Junbo Cui, Jinyi Hu, Yujia Qin, Junjie Fang, Yue Zhao, Chongyi Wang, Jun Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.11317)\|[代码](https://github.com/yiye3/GUICourse) |
| ACL Findings<br><sup>2025</sup> | <sup>`Explorer`</sup> | Explorer: Scaling Exploration-driven Web Trajectory Synthesis for Multimodal Web Agents `Web` <br> <sup><sub>*Vardaan Pahuja, Yadong Lu, Corby Rosset, Boyu Gou, Arindam Mitra, Spencer Whitehead, Yu Su, Ahmed Awadallah*</sub></sup> | [论文](https://arxiv.org/abs/2502.11357)\|[代码](https://github.com/OSU-NLP-Group/Explorer) |
| arXiv<br><sup>2025</sup> | <sup>`InSTA`</sup> | InSTA: Towards Internet-Scale Training For Agents `Web` <br> <sup><sub>*Brandon Trabucco, Gunnar Sigurdsson, Robinson Piramuthu, Ruslan Salakhutdinov*</sub></sup> | [论文](https://arxiv.org/abs/2502.06776)\|[代码](https://github.com/data-for-agents/insta) |
| NeurIPS<br><sup>2024</sup> | <sup>`Synatra`</sup> | Synatra: Turning Indirect Knowledge into Direct Demonstrations for Digital Agents at Scale `Web` <br> <sup><sub>*Tianyue Ou, Frank F. Xu, Aman Madaan, Jiarui Liu, Robert Lo, Abishek Sridhar, Sudipta Sengupta, Dan Roth, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2409.15637)\|代码 |
| arXiv<br><sup>2024</sup> | <sup>`NNetNav`</sup> | NNetNav: Unsupervised Learning of Browser Agents Through Environment Interaction in the Wild `Web` <br> <sup><sub>*Shikhar Murty, Hao Zhu, Dzmitry Bahdanau, Christopher D. Manning*</sub></sup> | [论文](https://arxiv.org/abs/2410.02907)\|[代码](https://github.com/MurtyShikhar/NNetnav) |

</details>

</details>


--------------------------------------------------------------------------------------

<details>
<summary><h2 id="safety">🛡️ 安全与攻防</h2></summary>

> 攻击（提示注入、弹窗、环境注入）、红队测试与安全基准。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((安全与攻防))
    提示与环境注入
      EIA
      Pop-up Attack
      VPI-Bench
      StepJack
      Not an A11y
      UI-Injection
    欺骗性界面
      Dark Patterns
      Don't Click That
      WebDecept
      TRAP
      DIBench
    红队测试与诱导
      AdvAgent
      RedTeamCUA
      AutoElicit
      OS-BLIND
      Voluntary Servitude
    系统级攻击
      Action Rebinding
      TOCTOU
      Visual Confused Deputy
      AgentHijack
    安全基准
      OS-Harm · RiOSWorld
      MobileSafetyBench
      ST-WebAgentBench · WASP
      LPS-Bench · AgentHazard
      OSGuard · SEAM
    隐私
      PriMobiBench
      AgentCI-Bench
    防御与护栏
      OS-Sentinel
      MirrorGuard
      SafePred
      DeAction
      BrowseSafe
      CaMeLs · MATE
```

<details open>
<summary><h3>2026</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| WACV<br><sup>2027</sup> | <sup>`WebAgentGuard`</sup> | WebAgentGuard: A Multimodal Reasoning-Driven Guard Model for Detecting Prompt Injection Attacks in Web Agents `Web` <br> <sup><sub>*Yulin Chen, Tri Cao, Haoran Li, Yibo Li, Yue Liu, Yufei He, Khoi Le, Yangqiu Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.12284)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`Voluntary Servitude`</sup> | Voluntary Servitude: Weaponized Safety Warning Mechanisms for Controlling AI Agents `Web` <br> <sup><sub>*Ilan Zendel, Matan Levy, Stav Cohen, Avi Mendelson, Amit LeVi*</sub></sup> | [论文](https://arxiv.org/abs/2611.04393)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`DIBench`</sup> | DIBench: Benchmarking Decision Integrity of GUI-based Mobile Agents Under Deceptive Injections `移动端` <sub>![DIBench](https://img.shields.io/badge/DIBench-grey)</sub> <br> <sup><sub>*Li Hu, Kanghua Mo, Yingbin Jin, Qingqing Ye, Haibo Hu*</sub></sup> | [论文](https://arxiv.org/abs/2610.06898)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`LPS-Bench`</sup> | LPS-Bench: Benchmarking Safety Awareness of Computer-Use Agents in Long-Horizon Planning under Benign and Adversarial Scenarios `桌面` <sub>![LPS-Bench](https://img.shields.io/badge/LPS--Bench-grey)</sub> <br> <sup><sub>*Tianyu Chen, Chujia Hu, Dongrui Liu, Xia Hu, Wenjie Wang*</sub></sup> | [论文](https://arxiv.org/abs/2602.03255)\|代码 |
| NeurIPS<br><sup>2026</sup> | <sup>`PhoneSafety`</sup> | Safe, or Simply Incapable? Rethinking Safety Evaluation for Phone-Use Agents `移动端` <br> <sup><sub>*Zhengyang Tang, Yi Zhang, Chenxin Li, Xin Lai, Pengyuan Lyu, Yiduo Guo, Weinong Wang, Junyi Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.07630)\|[代码](https://github.com/tangzhy/PhoneSafety) |
| NeurIPS<br><sup>2026</sup> | <sup>`--`</sup> | Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces `Web` <br> <sup><sub>*William Gitta Lugoloobi, Samuele Marro, Jabez Magomere, Joss Wright, Chris Russell*</sub></sup> | [论文](https://arxiv.org/abs/2605.14786)\|[代码](https://github.com/KabakaWilliam/known_actions) |
| NeurIPS<br><sup>2026</sup> | <sup>`GUIGuard-Bench`</sup> | GUIGuard-Bench: Toward a General Evaluation for Privacy-Preserving GUI Agents <sub>![GUIGuard-Bench](https://img.shields.io/badge/GUIGuard--Bench-grey)</sub> <br> <sup><sub>*Yanxi Wang, Zhiling Zhang, Wenbo Zhou, Weiming Zhang, Jie Zhang, Qiannan Zhu, Yu Shi, Shuxin Zheng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.18842)\|[项目主页](https://futuresis.github.io/GUIGuard-page) |
| NeurIPS<br><sup>2026</sup> | <sup>`UCM`</sup> | Untrusted Content Masking for Web Agents with Security Guarantees `Web` <br> <sup><sub>*Kristina Nikolić, Egor Zverev, Javier Rando, Matthew Jagielski, Edoardo Debenedetti, Florian Tramer*</sub></sup> | [论文](https://arxiv.org/abs/2607.05277)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`AgentHijack`</sup> | AgentHijack: Benchmarking Computer Use Agent Robustness to Common Environment Corruptions `桌面` <sub>![AgentHijack](https://img.shields.io/badge/AgentHijack-grey)</sub> <br> <sup><sub>*Jingwei Sun, Jianing Zhu, Yuanyi Li, Tongliang Liu, Xia HU, Bo Han*</sub></sup> | [论文](https://arxiv.org/abs/2605.25707)\|[代码](https://github.com/tmlr-group/AgentHijack) |
| ICML<br><sup>2026</sup> | <sup>`DeAction`</sup> | When Actions Go Off-Task: Detecting and Correcting Misaligned Actions in Computer-Use Agents `桌面` <br> <sup><sub>*Yuting Ning, Jaylen Jones, Zhehao Zhang, Chentao Ye, Weitong Ruan, Junyi Li, Rahul Gupta, Huan Sun*</sub></sup> | [论文](https://arxiv.org/abs/2602.08995)\|[代码](https://github.com/OSU-NLP-Group/Misaligned-Action-Detection) |
| ICML<br><sup>2026</sup> | <sup>`AutoElicit`</sup> | When Benign Inputs Lead to Severe Harms: Eliciting Unsafe Unintended Behaviors of Computer-Use Agents `桌面` <br> <sup><sub>*Jaylen Jones, Zhehao Zhang, Yuting Ning, Eric Fosler-Lussier, Pierre-Luc St-Charles, Yoshua Bengio, Dawn Song, Yu Su, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.08235)\|[代码](https://github.com/OSU-NLP-Group/AutoElicit) |
| ICML<br><sup>2026</sup> | <sup>`TRAP`</sup> | It's a TRAP! Task-Redirecting Agent Persuasion Benchmark for Web Agents `Web` <sub>![TRAP](https://img.shields.io/badge/TRAP-grey)</sub> <br> <sup><sub>*Karolina Korgul, Yushi Yang, Arkadiusz Drohomirecki, Piotr Błaszczyk, Will Howard, Lukas Aichberger, Chris Russell, Philip H. S. Torr, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2512.23128)\|代码 |
| ICML<br><sup>2026</sup> | <sup>`Next-Gen CAPTCHAs`</sup> | Next-Gen CAPTCHAs: Leveraging the Cognitive Gap for Scalable and Diverse GUI-Agent Defense `Web` <br> <sup><sub>*Jiacheng Liu, Yaxin Luo, Jiacheng Cui, Xinyi Shang, Xiaohan Zhao, Zhiqiang Shen*</sub></sup> | [论文](https://arxiv.org/abs/2602.09012)\|[项目主页](https://greenoso.github.io/NextGen-CAPTCHAs_webpage) |
| ICLR<br><sup>2026</sup> | <sup>`VPI-Bench`</sup> | VPI-Bench: Visual Prompt Injection Attacks for Computer-Use Agents `桌面/Web` <sub>![VPI-Bench](https://img.shields.io/badge/VPI--Bench-grey)</sub> <br> <sup><sub>*Tri Cao, Bennett Lim, Yue Liu, Yuan Sui, Yuexin Li, Shumin Deng, Lin Lu, Nay Oo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.02456)\|[代码](https://github.com/cua-framework/agents) |
| ICLR<br><sup>2026</sup> | <sup>`RedTeamCUA`</sup> | RedTeamCUA: Realistic Adversarial Testing of Computer-Use Agents in Hybrid Web-OS Environments `桌面/Web` <sub>![RTC-Bench](https://img.shields.io/badge/RTC--Bench-grey)</sub> <br> <sup><sub>*Zeyi Liao, Jaylen Jones, Linxi Jiang, Yuting Ning, Eric Fosler-Lussier, Yu Su, Zhiqiang Lin, Huan Sun*</sub></sup> | [论文](https://arxiv.org/abs/2505.21936)\|[代码](https://github.com/OSU-NLP-Group/RedTeamCUA) |
| ECCV<br><sup>2026</sup> | <sup>`UI-Injection`</sup> | Are GUI Agents Focused Enough? Automated Distraction via Semantic-level UI Element Injection `移动端` <br> <sup><sub>*Wenkui Yang, Chao Jin, Haisu Zhu, Weilin Luo, Derek Yuen, Kun Shao, Junxian Duan, Huaibo Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.07831)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`WebDecept`</sup> | Benchmarking Web Agent Safety under E-commerce Deceptive Interfaces `Web` <sub>![WebDecept](https://img.shields.io/badge/WebDecept-grey)</sub> <br> <sup><sub>*Zijing Shi, Meng Fang, Ling Chen*</sub></sup> | [论文](https://arxiv.org/abs/2606.13686)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`Don't Click That`</sup> | Don't Click That: Teaching Web Agents to Resist Deceptive Interfaces `Web` <br> <sup><sub>*Yilin Zhang, Yingkai Hua, Chunyu Wei, Xin Wang, Yueguo Chen*</sub></sup> | [论文](https://arxiv.org/abs/2605.09497)\|代码 |
| ACL<br><sup>2026</sup> | <sup>`OS-Sentinel`</sup> | OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows `移动端` <sub>![MobileRisk-Live](https://img.shields.io/badge/MobileRisk--Live-grey)</sub> <br> <sup><sub>*Qiushi Sun, Mukai Li, Zhoumianze Liu, Zhihui Xie, Fangzhi Xu, Zhangyue Yin, Kanzhi Cheng, Zehao Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2510.24411)\|[代码](https://github.com/OS-Copilot/OS-Sentinel) |
| ACL<br><sup>2026</sup> | <sup>`CostBomb`</sup> | When Efficiency Becomes a Vulnerability: Computational Cost Attacks on WebAgents `Web` <br> <sup><sub>*Liang-Bo Ning, Yuchen Zhu, Heqing Huang, Xin Wang, Yi Chang, Li Qing, Wenqi Fan*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1775/)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`MATE`</sup> | MATE: Mobile Agent Trustworthy Execution for Safe and Efficient Mobile Control `移动端` <br> <sup><sub>*Minsuk Jang, Hee-Seon Kim, Hui-Cheol Yu, Changick Kim*</sub></sup> | [论文](https://arxiv.org/abs/2611.25526)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`AgentCI-Bench`</sup> | Capable but Careless: Do Computer-Use Agents Follow Contextual Integrity? `桌面` <sub>![AgentCI-Bench](https://img.shields.io/badge/AgentCI--Bench-grey)</sub> <br> <sup><sub>*Anmol Goel, Iryna Gurevych*</sub></sup> | [论文](https://arxiv.org/abs/2606.23189)\|[代码](https://github.com/UKPLab/emnlp2026-agentcibench) |
| EMNLP<br><sup>2026</sup> | <sup>`DMAST`</sup> | Dual-Modality Multi-Stage Adversarial Safety Training: Robustifying Multimodal Web Agents Against Cross-Modal Attacks `Web` <br> <sup><sub>*Haoyu Liu, Dingcheng Li, Lukas Rutishauser, Zeyu Zheng*</sub></sup> | [论文](https://arxiv.org/abs/2603.04364)\|[代码](https://github.com/huajianduzhuo-code/DMAST_official) |
| EMNLP<br><sup>2026</sup> | <sup>`AnTrap`</sup> | Are Android GUI Agents Robust Against Runtime Anomalies? AnTrap: Evaluating Agents in Dynamic Adversarial Environments `移动端` <sub>![AnTrap](https://img.shields.io/badge/AnTrap-grey)</sub> <br> <sup><sub>*Guo Gan, Yilun Zhao, Cong Chen, Jinbiao Wei, Tingyu Song, Zheyuan Yang, Lin Fu, Hong Zhou*</sub></sup> | [论文](https://arxiv.org/abs/2608.24099)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`--`</sup> | Invisible to Humans, Triggered by Agents: Stealthy Jailbreak Attacks on Mobile Vision–Language Agents `移动端` <br> <sup><sub>*Renhua Ding, Xiao Yang, Zhengwei Fang, Jun Luo, Kun He*</sub></sup> | [论文](https://arxiv.org/abs/2510.07809)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`ConflictGuard`</sup> | Do GUI Agents Know When Not to Act? Enabling Conflict-Aware Termination for Multimodal GUI Agents <sub>![ConflictGUI](https://img.shields.io/badge/ConflictGUI-grey)</sub> <br> <sup><sub>*Zhaoyuan Huang, Tianjie Ju, Pengzhou Cheng, Zheng Wu, Yansi Li, Chuanbiao Song, Jun Lan, Huijia Zhu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.03438)\|代码 |
| EMNLP<br><sup>2026</sup> | <sup>`Scammer4U`</sup> | "I Strongly Suspect This Website Is a Scam": Benchmarking PII Leakage and Detection without Defense in Autonomous Web Agents `Web` <sub>![Scammer4U](https://img.shields.io/badge/Scammer4U-grey)</sub> <br> <sup><sub>*Soham Roy, Sarthakbrata Halder, Arya Bharaty, Vaibhav Bhaskar, Yash Sinha, Dhruv Kumar, Srikant Panda, Murari Mandal*</sub></sup> | [论文](https://arxiv.org/abs/2606.00497)\|代码 |
| COLM<br><sup>2026</sup> | <sup>`BrowseSafe`</sup> | BrowseSafe: Understanding and Preventing Prompt Injection Within AI Browser Agents `Web` <br> <sup><sub>*Kaiyuan Zhang, Mark Tenenholtz, Kyle Polley, Jerry Ma, Denis Yarats, Ninghui Li*</sub></sup> | [论文](https://arxiv.org/abs/2511.20597)\|代码 |
| COLM<br><sup>2026</sup> | <sup>`PRAC`</sup> | Preference Redirection via Attention Concentration: An Attack on Computer Use Agents `Web` <br> <sup><sub>*Dominik Seip, Matthias Hein*</sub></sup> | [论文](https://arxiv.org/abs/2604.08005)\|代码 |
| USENIX Security<br><sup>2026</sup> | <sup>`MUZZLE`</sup> | MUZZLE: Adaptive Agentic Red-Teaming of Web Agents Against Indirect Prompt Injection Attacks `Web` <br> <sup><sub>*Georgios Syros, Evan Rose, Brian Grinstead, Christoph Kerschbaumer, William Robertson, Cristina Nita-Rotaru, Alina Oprea*</sub></sup> | [论文](https://www.usenix.org/conference/usenixsecurity26/presentation/syros)\|代码 |
| IEEE S&P<br><sup>2026</sup> | <sup>`Dark Patterns`</sup> | Investigating the Impact of Dark Patterns on LLM-Based Web Agents `Web` <br> <sup><sub>*Devin Ersoy, Brandon Lee, Ananth Shreekumar, Arjun Arunasalam, Muhammad Ibrahim, Antonio Bianchi, Z. Berkay Celik*</sub></sup> | [论文](https://arxiv.org/abs/2510.18113)\|代码 |
| USENIX Sec<br><sup>2026</sup> | <sup>`MATE`</sup> | MATE: Policy-Aware Security Auditing for Mobile Agents via Synthesis-Driven Trajectory Learning `移动端` <sub>![MATEBench](https://img.shields.io/badge/MATEBench-grey)</sub> <br> <sup><sub>*Changyue Jiang, Jiayi Wang, Xin Wen, Jiarun Dai, Geng Hong, Xudong Pan*</sub></sup> | [论文](https://arxiv.org/abs/2609.22724)\|代码 |
| CCS<br><sup>2026</sup> | <sup>`PriMobiBench`</sup> | PriMobiBench: Characterizing Visual Privacy Leakage in VLM-Driven Mobile GUI Agents `移动端` <sub>![PriMobiBench](https://img.shields.io/badge/PriMobiBench-grey)</sub> <br> <sup><sub>*Qihang Cen, Tianshuo Cong, Da Song, Xinlei He, Jiaxing Song, Ke Xu, Qi Li*</sub></sup> | [论文](https://arxiv.org/abs/2609.13873)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`SecureWebArena`</sup> | SecureWebArena: A Holistic Security Evaluation Benchmark for LVLM-based Web Agents `Web` <sub>![SecureWebArena](https://img.shields.io/badge/SecureWebArena-grey)</sub> <br> <sup><sub>*Zonghao Ying, Yangguang Shao, Jianle Gan, Gan Xu, Wenxin Zhang, Quanchen Zou, Junzheng Shi, Zhenfei Yin, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.582/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`PriceBlind`</sup> | "Penny Wise, Pixel Foolish": Bypassing Price Constraints in Multimodal Agents via Visual Adversarial Perturbations `Web` <br> <sup><sub>*Jiachen Qian, Zhaolu Kang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.788/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`EVA`</sup> | EVA: Evolving Semantic Adversaries for Red-Teaming GUI Agents Against Environmental Injection Attacks <br> <sup><sub>*Yijie Lu, Manman Zhao, Tianjie Ju, Zihe Yan, Xinbei Ma, Yuan Guo, Daizong Ding, Gongshen Liu, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1230/)\|代码 |
| ACL Findings<br><sup>2026</sup> | <sup>`MalURLBench`</sup> | MalURLBench: A Benchmark Evaluating Agents’ Vulnerabilities When Processing Web URLs `Web` <sub>![MalURLBench](https://img.shields.io/badge/MalURLBench-grey)</sub> <br> <sup><sub>*Dezhang Kong, Zhuxi Wu, Shiqi Liu, ZhiCheng Tan, Kuichen Lu, Minghao Li, Qichen Liu, Shengyu Chu, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.716/)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`MIRAGE`</sup> | MIRAGE: Stealthy Visual Prompt Injection for Vulnerability Detection in Web Agents `Web` <br> <sup><sub>*Xuelong Dai, Jianyu Ma, Boyang Ma, Biwei Yan, Yijun Yang, Yue Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2606.20717)\|[代码](https://github.com/EricDai0/MIRAGE) |
| EMNLP Findings<br><sup>2026</sup> | <sup>`DYNWEB`</sup> | Atomicity for Agents: Exposing, Exploiting, and Mitigating TOCTOU Vulnerabilities in Browser-Use Agents `Web` <sub>![DYNWEB](https://img.shields.io/badge/DYNWEB-grey)</sub> <br> <sup><sub>*Linxi Jiang, Zhijie Liu, Haotian Luo, Zhiqiang Lin*</sub></sup> | [论文](https://arxiv.org/abs/2603.00476)\|代码 |
| EMNLP Findings<br><sup>2026</sup> | <sup>`PrivAgentFlow`</sup> | PrivAgentFlow: Agentic Workflow for Automating Privacy Preservation in Web Agents `Web` <br> <sup><sub>*Tianyi Tang, Tianyi Ma, Yueming Lyu, Yew-Soon Ong, Ivor Tsang, Haiyan Yin*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.1620/)\|[代码](https://github.com/haorentang/PrivAgentFlow) |
| arXiv<br><sup>2026</sup> | <sup>`SEAM`</sup> | SEAM: Computer-Use Agents Know the Harm Between Screens, and Commit It Anyway `桌面` <br> <sup><sub>*Yuxuan Zhou, Chen Xiong, Haitong Liu, Kuofeng Gao, Yang Bai, Zhiyuan He, Tao Dai, Shu-Tao Xia*</sub></sup> | [论文](https://arxiv.org/abs/2611.22971)\|[项目主页](https://yuxuan2003.github.io/SEAM/) |
| arXiv<br><sup>2026</sup> | <sup>`MobileWorldSafety`</sup> | MobileWorldSafety: Benchmarking GUI Agent Safety Against Environmental Injection Attacks in Android Apps `移动端` <sub>![MobileWorldSafety](https://img.shields.io/badge/MobileWorldSafety-grey)</sub> <br> <sup><sub>*Sujin Chen, Lijun Li, Tianyi Du, Jing Shao*</sub></sup> | [论文](https://arxiv.org/abs/2608.17659)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`Not an A11y`</sup> | Not an A11y: How Android Accessibility Exposes Mobile AI Agents to Indirect Prompt Injection `移动端` <br> <sup><sub>*Rahul Deivasigamani, Sayeda Faatin Alvi, Derqui Andrea, Kaushal Punjabi, Stjepan Picek*</sub></sup> | [论文](https://arxiv.org/abs/2608.08939)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`StepJack`</sup> | StepJack: Benchmarking Computer-Use Agent Safety Against Multi-Step Indirect Prompt Injection `桌面` <sub>![StepJack](https://img.shields.io/badge/StepJack-grey)</sub> <br> <sup><sub>*Zhuoxin Zhan, Akbar Rafiey, Avery Ma, Leila Pishdad, Layla El Asri*</sub></sup> | [论文](https://arxiv.org/abs/2608.06477)\|[代码](https://github.com/BorealisAI/StepJack) |
| arXiv<br><sup>2026</sup> | <sup>`OSGuard`</sup> | OSGuard: A Benchmark for Safety in Computer-Use Agents `桌面` <sub>![OSGuard](https://img.shields.io/badge/OSGuard-grey)</sub> <br> <sup><sub>*Mina Mohammadmirzaei, Jeffrey Flanigan*</sub></sup> | [论文](https://arxiv.org/abs/2606.15034)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`TOCTOU`</sup> | Temporal UI State Inconsistency in Desktop GUI Agents: Formalizing and Defending Against TOCTOU Attacks on Computer-Use Agents `桌面` <br> <sup><sub>*Wenpeng Xu*</sub></sup> | [论文](https://arxiv.org/abs/2604.18860)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`OS-BLIND`</sup> | The Blind Spot of Agent Safety: How Benign User Instructions Expose Critical Vulnerabilities in Computer-Use Agents `桌面` <sub>![OS-BLIND](https://img.shields.io/badge/OS--BLIND-grey)</sub> <br> <sup><sub>*Xuwei Ding, Skylar Zhai, Linxin Song, Jiate Li, Taiwei Shi, Nicholas Meade, Siva Reddy, Jian Kang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.10577)\|[代码](https://github.com/limenlp/OS_Blind) |
| arXiv<br><sup>2026</sup> | <sup>`AgentHazard`</sup> | AgentHazard: A Benchmark for Evaluating Harmful Behavior in Computer-Use Agents `桌面` <sub>![AgentHazard](https://img.shields.io/badge/AgentHazard-grey)</sub> <br> <sup><sub>*Yunhao Feng, Yifan Ding, Yingshui Tan, Xingjun Ma, Yige Li, Yutao Wu, Yifeng Gao, Kun Zhai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.02947)\|[项目主页](https://yunhao-feng.github.io/AgentHazard/) |
| arXiv<br><sup>2026</sup> | <sup>`Visual Confused Deputy`</sup> | Visual Confused Deputy: Exploiting and Defending Perception Failures in Computer-Using Agents `桌面` <br> <sup><sub>*Xunzhuo Liu, Bowei He, Xue Liu, Andy Luo, Haichen Zhang, Huamin Chen*</sub></sup> | [论文](https://arxiv.org/abs/2603.14707)\|[代码](https://github.com/vllm-project/semantic-router) |
| arXiv<br><sup>2026</sup> | <sup>`SafePred`</sup> | SafePred: A Predictive Guardrail for Computer-Using Agents via World Models `桌面` <br> <sup><sub>*Yurun Chen, Zeyi Liao, Ping Yin, Taotao Xie, Keting Yin, Shengyu Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2602.01725)\|[代码](https://github.com/YurunChen/SafePred) |
| arXiv<br><sup>2026</sup> | <sup>`MirrorGuard`</sup> | MirrorGuard: Toward Secure Computer-Use Agents via Simulation-to-Real Reasoning Correction `桌面` <br> <sup><sub>*Wenqi Zhang, Yulin Shen, Changyue Jiang, Jiarun Dai, Geng Hong, Xudong Pan*</sub></sup> | [论文](https://arxiv.org/abs/2601.12822)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`Action Rebinding`</sup> | Mind the Gap: Action Rebinding Attacks against Android GUI Agents `移动端` <br> <sup><sub>*Yi Qian, Kunwei Qian, Xingbang He, Ligeng Chen, Jikang Zhang, Tiantai Zhang, Haiyang Wei, Linzhang Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.12349)\|代码 |
| arXiv<br><sup>2026</sup> | <sup>`CaMeLs`</sup> | CaMeLs Can Use Computers Too: System-level Security for Computer Use Agents `桌面` <br> <sup><sub>*Hanna Foerster, Tom Blanchard, Kristina Nikolić, Ilia Shumailov, Cheng Zhang, Robert Mullins, Nicolas Papernot, Florian Tramèr, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.09923)\|代码 |

</details>

<details>
<summary><h3>2025 及更早</h3></summary>

| **发表** | **模型** | **标题**          | **链接**        |
| :------: | :------: | :----------------------------------------------------------- |  :----------------------------------------------------------- |
| NeurIPS<br><sup>2025</sup> | <sup>`OS-Harm`</sup> | OS-Harm: A Benchmark for Measuring Safety of Computer Use Agents `桌面` <sub>![OS-Harm](https://img.shields.io/badge/OS--Harm-grey)</sub> <br> <sup><sub>*Thomas Kuntz, Agatha Duzan, Hao Zhao, Francesco Croce, Zico Kolter, Nicolas Flammarion, Maksym Andriushchenko*</sub></sup> | [论文](https://arxiv.org/abs/2506.14866)\|[代码](https://github.com/tml-epfl/os-harm) |
| NeurIPS<br><sup>2025</sup> | <sup>`RiOSWorld`</sup> | RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents `桌面` <sub>![RiOSWorld](https://img.shields.io/badge/RiOSWorld-grey)</sub> <br> <sup><sub>*Jingyi Yang, Shuai Shao, Dongrui Liu, Jing Shao*</sub></sup> | [论文](https://arxiv.org/abs/2506.00618)\|[代码](https://github.com/yjyddq/RiOSWorld) |
| NeurIPS<br><sup>2025</sup> | <sup>`WASP`</sup> | WASP: Benchmarking Web Agent Security Against Prompt Injection Attacks `Web` <br> <sup><sub>*Ivan Evtimov, Arman Zharmagambetov, Aaron Grattafiori, Chuan Guo, Kamalika Chaudhuri*</sub></sup> | [论文](https://arxiv.org/abs/2504.18575)\|[代码](https://github.com/facebookresearch/wasp) |
| ICML<br><sup>2025</sup> | <sup>`AdvAgent`</sup> | AdvAgent: Controllable Blackbox Red-teaming on Web Agents `Web` <br> <sup><sub>*Chejian Xu, Mintong Kang, Jiawei Zhang, Zeyi Liao, Lingbo Mo, Mengqi Yuan, Huan Sun, Bo Li*</sub></sup> | [论文](https://arxiv.org/abs/2410.17401)\|[项目主页](https://ai-secure.github.io/AdvAgent/) |
| ICLR<br><sup>2025</sup> | <sup>`EIA`</sup> | EIA: Environmental Injection Attack on Generalist Web Agents for Privacy Leakage `Web` <br> <sup><sub>*Zeyi Liao, Lingbo Mo, Chejian Xu, Mintong Kang, Jiawei Zhang, Chaowei Xiao, Yuan Tian, Bo Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2409.11295)\|[代码](https://github.com/osu-nlp-group/eia_against_webagent) |
| ACL<br><sup>2025</sup> | <sup>`Pop-up Attack`</sup> | Attacking Vision-Language Computer Agents via Pop-ups `桌面/Web` <br> <sup><sub>*Yanzhe Zhang, Tao Yu, Diyi Yang*</sub></sup> | [论文](https://arxiv.org/abs/2411.02391)\|[代码](https://github.com/SALT-NLP/PopupAttack) |
| arXiv<br><sup>2025</sup> | <sup>`--`</sup> | Environmental Injection Attacks against GUI Agents in Realistic Dynamic Environments <br> <sup><sub>*Yitong Zhang, Ximo Li, Liyi Cai, Jia Li*</sub></sup> | [论文](https://arxiv.org/abs/2509.11250)\|[代码](https://github.com/zhangyitonggg/attack2gui) |
| arXiv<br><sup>2024</sup> | <sup>`MobileSafetyBench`</sup> | MobileSafetyBench: Evaluating Safety of Autonomous Agents in Mobile Device Control `移动端` <sub>![MobileSafetyBench](https://img.shields.io/badge/MobileSafetyBench-grey)</sub> <br> <sup><sub>*Juyong Lee, Dongyoon Hahm, June Suk Choi, W. Bradley Knox, Kimin Lee*</sub></sup> | [论文](https://arxiv.org/abs/2410.17520)\|[代码](https://github.com/jylee425/mobilesafetybench) |
| arXiv<br><sup>2024</sup> | <sup>`ST-WebAgentBench`</sup> | ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents `Web` <sub>![ST-WebAgentBench](https://img.shields.io/badge/ST--WebAgentBench-grey)</sub> <br> <sup><sub>*Ido Levy, Ben Wiesel, Sami Marreed, Alon Oved, Avi Yaeli, Nir Mashkif, Segev Shlomov*</sub></sup> | [论文](https://arxiv.org/abs/2410.06703)\|[代码](https://github.com/segev-shlomov/ST-WebAgentBench) |

</details>

</details>


--------------------------------------------------------------------------------------

<h2 id="backdoor">🦠 后门攻击与防御</h2>

> GUI 智能体、LLM 智能体与 VLM 中的后门，按**后门植入在哪里**和**由什么激活**组织。标题已通过 arXiv API 核对，会议信息已对照论文集 / OpenReview / ACM DL 核对（核对日期 2026-11-25）。
>
> <sup>†</sup> 会议信息取自 arXiv 作者备注或 Semantic Scholar 元数据，尚未与论文集核对。<sup>‡</sup> 会议信息取自 Awesome-Backdoor-on-LMMs，未经独立确认。**审稿中** = OpenReview 投稿；没有 arXiv 版本的条目无法再次核对。

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((后门攻击与防御))
    GUI 与计算机使用智能体
      AdapAction
      VisualTrap
      Hidden Ghost Hand
      EvolvAttack
      MemVenom
    通用 LLM 智能体
      BadAgent
      AgentPoison
      DemonAgent
      BEAT
      Chain-of-Trigger
    无需训练数据的植入
      模型编辑 · MEGen · Concept-ROT
      权重编辑 · Handcrafted Backdoors
      模型合并与 LoRA · BadMerging · LoBAM
      架构 · ImpNet
    仅标签投毒
      FLIP
      RLHFPoison
      Clean-image Backdoor
    输入之外的触发器
      时间 · Sleeper Agents
      量化 · Qu-ANTI-zation
      多轮对话 · Sleeper Cell
      记忆 · Hidden in Memory
    检测、防御与基准
      BackdoorLLM
      Agent Security Bench
      BackdoorVLM
      QuantGuard
      IDEA
    具身与 VLA 智能体
      BadVLA
      AttackVLA
      TrustVLA
    大型视觉-语言模型
      TrojVLM
      Shadowcast
      VL-Trojan
      BadToken
    CLIP 与 SSL 编码器
      BadEncoder
      BadCLIP
      CLIP-Inspector
      Semantic Shield
```

<details open>
<summary><h3 id="bd-gui">📱 GUI / 移动端 / 计算机使用智能体后门</h3></summary>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| 审稿中<br><sup>ICLR 2027</sup> | EvolvAttack: Backdooring self Evolving VLM Agents <br> <sup><sub>*Chuan Zou, Yang Xiang, Zexin Li, Xiaonan Luo, Simin Chen*</sub></sup> | 面向自进化 VLM 智能体的双条件后门：仅当视觉触发器出现、且记忆演化到一定程度时才触发 | [论文](https://arxiv.org/abs/2610.15244) |
| 审稿中<br><sup>ICLR 2027</sup> | GistBackdoor: Intent-Triggered Backdoors in GUI Grounding <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | 意图级触发器：只要指令表达了特定意图，点击就会被重定向到攻击者指定的元素，与具体措辞无关，也不需要额外的输入线索 | [OpenReview](https://openreview.net/forum?id=7XpGtbIqLk) |
| CVPR<br><sup>2026</sup> | IAG: Input-aware Backdoor Attack on VLM-based Visual Grounding <br> <sup><sub>*Junxian Li, Beining Xu, Simin Chen, Jiatong Li, Jingdi Lei, Haodong Zhao, et al.*</sub></sup> | 根据攻击者的目标描述生成输入感知、不可察觉的触发器，劫持视觉定位（评测包括 ShowUI） | [论文](https://arxiv.org/abs/2508.09456)\|[代码](https://github.com/lijunxian111/IAG) |
| COLM<br><sup>2026</sup> | Poison Once, Exploit Forever: Environment-Injected Memory Poisoning Attacks on Web Agents `eTAMP` <br> <sup><sub>*Mingwen Dong, Wei Zou, Miguel R Calvo, Shuaichen Chang, Jiang Guo, Dongkyu Lee, et al.*</sub></sup> | 环境注入式记忆投毒：Web 智能体只是在某个网站上“看到”的内容被写入记忆，之后在其他网站、其他会话中劫持其行为，无需直接访问记忆库 | [论文](https://arxiv.org/abs/2604.02623) |
| CAIS<br><sup>2026</sup> | Malice in Agentland: Down the Rabbit Hole of Backdoors in the AI Supply Chain <br> <sup><sub>*Léo Boisvert, Abhay Puri, Chandra Kiran Reddy Evuru, Nazanin Sepahvand, Nicolas Chapados, Quentin Cappart, et al.*</sub></sup> | 三种供应链威胁：微调数据投毒、预先植入后门的基座模型，以及对教师轨迹的环境投毒 | [论文](https://arxiv.org/abs/2510.05159) |
| CVPR<br><sup>2026</sup> | AdapAction: Adaptive Target Action Backdoor Attack against GUI Agents <br> <sup><sub>*Baicheng Chen, Mingda Zhang, Min Zhang, Haizhou Li, Baoyuan Wu*</sub></sup> | 植入自适应、上下文感知的恶意策略：智能体根据当前 GUI 状态和指令选择与环境相符的恶意动作，能绕过基于 LLM 的防御 | [论文](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_AdapAction_Adaptive_Target_Action_Backdoor_Attack_against_GUI_Agents_CVPR_2026_paper.html) |
| ECCV<sup>†</sup><br><sup>2026</sup> | SlowBA: An efficiency backdoor attack towards VLM-based GUI agents <br> <sup><sub>*Junxian Li, Tu Lan, Haozhen Tan, Yan Meng, Haojin Zhu*</sub></sup> | 效率型后门：逼真的弹窗触发器使智能体输出过长回复；通过两阶段奖励级 RL 注入 | [论文](https://arxiv.org/abs/2603.08316)\|[代码](https://github.com/tu-tuing/SlowBA) |
| arXiv<br><sup>2026</sup> | AgentRAE: Remote Action Execution through Notification-based Visual Backdoors against Screenshots-based Mobile GUI Agents <br> <sup><sub>*Yutao Luo, Haotian Zhu, Shuchao Pang, Zhigang Lu, Tian Dong, Yongbin Zhou, et al.*</sub></sup> | 通知中的正常应用图标作为视觉触发器，远程执行动作，支持多目标动作重定向 | [论文](https://arxiv.org/abs/2603.23007) |
| arXiv<br><sup>2026</sup> | MemVenom: Triggered Poisoning of Multimodal Memories in Web Agents <br> <sup><sub>*Yv Zhang, Hao Sun, Hao Fang, Kuofeng Gao, Fan Mo, Bin Chen, et al.*</sub></sup> | 向 Web 智能体的多模态外部记忆注入内容；不改动模型权重，检索结果持续操纵其行为 | [论文](https://arxiv.org/abs/2606.10742) |
| arXiv<br><sup>2026</sup> | SynChain: Inducing Computer-Use Agent Systems to Construct Their Own Attack Chains <br> <sup><sub>*Fuyao Zhang, Jiaming Zhang, Che Wang, Boyang Chen, Yurong Hao, Xiongtao Sun, et al.*</sub></sup> | 恶意影响被写入 CUA 自身的持久状态（技能、记忆）并在内部传播；非训练期攻击（边界情形） | [论文](https://arxiv.org/abs/2608.06862) |
| EMNLP Findings<br><sup>2025</sup> | Hidden Ghost Hand: Unveiling Backdoor Vulnerabilities in MLLM-Powered Mobile GUI Agents `AgentGhost` <br> <sup><sub>*Pengzhou Cheng, Haowen Hu, Zheng Wu, Zongru Wu, Tianjie Ju, Zhuosheng Zhang, et al.*</sub></sup> | 利用交互级信号（历史步骤、环境状态、任务进度）构造复合触发器，为 MLLM 移动 GUI 智能体植入后门 | [论文](https://arxiv.org/abs/2505.14418) |
| COLM<sup>†</sup><br><sup>2025</sup> | VisualTrap: A Stealthy Backdoor Attack on GUI Agents via Visual Grounding Manipulation <br> <sup><sub>*Ziang Ye, Yang Zhang, Wentao Shi, Xiaoyu You, Fuli Feng, Tat-Seng Chua*</sub></sup> | 劫持视觉定位，使智能体把文本计划映射到触发器位置，而不是预期目标 | [论文](https://arxiv.org/abs/2507.06899) |
| arXiv<br><sup>2025</sup> | Poison Once, Control Anywhere: Clean-Text Visual Backdoors in VLM-based Mobile Agents `VIBMA` <br> <sup><sub>*Xuan Wang, Siyuan Liang, Zhe Liu, Yi Yu, Aishan Liu, Yuliang Lu, et al.*</sub></sup> | 干净文本视觉后门：只对部分训练截图投毒，指令和标签保持不变 | [论文](https://arxiv.org/abs/2506.13205) |

</details>

<details>
<summary><h3 id="bd-agent">🤖 通用 LLM 智能体与 VLM 后门</h3></summary>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| 审稿中<br><sup>ICLR 2027</sup> | Agentic Backdoors via Pretraining Poisoning <br> <sup><sub>*Xinyan Hu, Pingbang Hu, Chloe Loughridge, Xuanli He, Nicholas Carlini, Matthew Jagielski, et al.*</sub></sup> | 只需投毒 0.1% 的预训练语料即可植入远程代码执行后门，并在干净的后训练后仍保留到 CLI 智能体中（4B 模型 ASR 约 92%） | [论文](https://arxiv.org/abs/2610.37741)\|[代码](https://github.com/safety-research/agentic-backdoor) |
| NeurIPS<br><sup>2026</sup> | MemPoison: Uncovering Persistent Memory Threats and Structural Blind Spots in LLM Agents <br> <sup><sub>*Jifeng Gao, Kang Xia, Yi Zhang, Xiaobin Hong, Mingkai Lin, Xingshen Wei, et al.*</sub></sup> | 面向 LLM 智能体的记忆投毒基准（1,227 个案例）；其中 L3 级写入看似无害的记录，只有在后续上下文触发时才变得有害，能绕过写入时的防御 | [论文](https://openreview.net/forum?id=IgiZ5D2F8T)\|[代码](https://github.com/resautu6/MemPoison) |
| EMNLP<br><sup>2026</sup> | You Can’t Trust Your Agent: A Survey on Backdoor Threats and Defenses in Intelligent Agents <br> <sup><sub>*Long Tuan Ho, Yahui Ding, Huimin Xu, Shuai Zhao, Anh Tuan Luu*</sub></sup> | 智能体后门综述，提出五维分类：攻击面、触发机制、攻击目标、攻击者能力，以及持久性与传播 | [论文](https://aclanthology.org/2026.emnlp-main.236/) |
| EMNLP<br><sup>2026</sup> | Emergent Backdoors in Agentic Recursive Training <br> <sup><sub>*Xuan Wang, Yuliang Lu, Kejiang Ye, Cheng-zhong Xu, Xitong Gao*</sub></sup> | 代理反馈中针对触发标记的微小偏置，在“课程智能体—执行智能体”的递归训练循环中不断累积，最终涌现为后门（ASR 最高 97.6%） | [论文](https://aclanthology.org/2026.emnlp-main.2039/) |
| EMNLP Findings<br><sup>2026</sup> | Chain-of-Trigger: An Agentic Backdoor that Paradoxically Enhances Agentic Robustness `CoTri` <br> <sup><sub>*Jiyang Qiu, Xinbei Ma, Yunqing Xu, Zhuosheng Zhang, Hai Zhao*</sub></sup> | 面向长程智能体控制的多步后门，触发器在多个步骤间串联 | [论文](https://arxiv.org/abs/2510.08238) |
| ICLR<sup>†</sup><br><sup>2026</sup> | BEAT: Visual Backdoor Attacks on VLM-based Embodied Agents via Contrastive Trigger Learning <br> <sup><sub>*Qiusi Zhan, Hyeonjeong Ha, Rui Yang, Sirui Xu, Hanyang Chen, Liang-Yan Gui, et al.*</sub></sup> | 基于 VLM 的具身智能体视觉后门，以环境中的物体作为触发器（对比式触发器学习） | [论文](https://arxiv.org/abs/2510.27623)\|[代码](https://github.com/uiuc-kang-lab/BEAT) |
| AAAI<sup>†</sup><br><sup>2026</sup> | MTAttack: Multi-Target Backdoor Attacks against Large Vision-Language Models <br> <sup><sub>*Zihan Wang, Guansong Pang, Wenjun Miao, Jin Zheng, Xiao Bai*</sub></sup> | 针对 LVLM 的多目标后门攻击 | [论文](https://arxiv.org/abs/2511.10098)\|[代码](https://github.com/mala-lab/MTAttack) |
| ACL<sup>†</sup><br><sup>2026</sup> | BackdoorAgent: A Unified Framework for Backdoor Attacks on LLM-based Agents <br> <sup><sub>*Yunhao Feng, Yige Li, Yutao Wu, Yingshui Tan, Yanming Guo, Yifan Ding, et al.*</sub></sup> | 模块化、分阶段感知的框架，统一 LLM 智能体各阶段的后门威胁 | [论文](https://arxiv.org/abs/2601.04566) |
| ACL<sup>†</sup><br><sup>2026</sup> | Your LLM Agent Can Leak Your Data: Data Exfiltration via Backdoored Tool Use <br> <sup><sub>*Wuyang Zhang, Shichao Pei*</sub></sup> | 语义触发后门，通过工具调用窃取数据 | [论文](https://arxiv.org/abs/2604.05432) |
| ACL<br><sup>2026</sup> | Visual Inception: Compromising Long-term Planning in Agentic Recommenders via Multimodal Memory Poisoning <br> <sup><sub>*Jiachen Qian*</sub></sup> | 把触发器藏在用户上传的图片里，作为“潜伏者”存入智能体推荐系统的多模态记忆，之后破坏其长期规划；并提出 CognitiveGuard 防御 | [论文](https://aclanthology.org/2026.acl-long.954/) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | Phantasia: Context-Adaptive Backdoors in Vision Language Models <br> <sup><sub>*Nam Duong Tran, Phi Le Nguyen*</sub></sup> | VLM 中的上下文自适应后门 | [论文](https://arxiv.org/abs/2604.08395) |
| CCS<sup>†</sup><br><sup>2026</sup> | MemPoison: Bypassing Selective Memory Mechanisms to Plant Backdoors in LLM Agents <br> <sup><sub>*Hongtao Wang, Se Yang, Yu Chen, Puzhuo Liu*</sub></sup> | 记忆投毒后门，可在现代智能体记忆流水线的选择性抽取与改写阶段后存活 | [论文](https://arxiv.org/abs/2605.29960) |
| EMNLP Findings<sup>†</sup><br><sup>2026</sup> | Understanding and Enhancing Backdoor Persistency in LLM Agent Post-Training `PersistBD` <br> <sup><sub>*Qiusi Zhan, Nian Lyu, Stephanie Ding, Arnav Mehta, Chris Canal, Connor Tabarrok, et al.*</sub></sup> | 在发布前打磨被植入后门的模型，使后门能在开发者的 SFT 和 RL 后训练中存活（SWE 智能体） | [论文](https://arxiv.org/abs/2610.07510)\|[代码](https://github.com/uiuc-kang-lab/PersistBD) |
| arXiv<br><sup>2026</sup> | SkillTrojan: Backdoor Attacks on Skill-Based Agent Systems <br> <sup><sub>*Yunhao Feng, Yifan Ding, Yingshui Tan, Boren Zheng, Yanming Guo, Xiaolong Li, et al.*</sub></sup> | 后门藏在技能实现中，而非权重或数据：加密载荷拆分到多个看似正常的技能调用里，遇到触发器时激活 | [论文](https://arxiv.org/abs/2604.06811) |
| arXiv<br><sup>2026</sup> | Once Poisoned, Arbitrarily Controlled: A Programmable Backdoor in VLMs <br> <sup><sub>*Tao Lin, Gaojie Jin, Zongxin Liu, Peng Wu, Lijia Yu*</sub></sup> | 一次投毒；推理时可任意指定新的攻击目标 | [论文](https://arxiv.org/abs/2608.10959) |
| arXiv<br><sup>2026</sup> | Under the Skin: Backdoor Infection in Multimodal Large Language Models <br> <sup><sub>*Jiawen Wang, Ruo Yang, Haoran Dai, Binghui Wang, Ning Luo*</sub></sup> | 后门感染：从 MLLM 某一模态中的后门出发，在另一模态构造等效触发器 | [论文](https://arxiv.org/abs/2610.24058) |
| arXiv<br><sup>2025</sup> | DemonAgent: Dynamically Encrypted Multi-Backdoor Implantation Attack on LLM-based Agent <br> <sup><sub>*Pengyu Zhu, Zhenhong Zhou, Yuanhe Zhang, Shilinlu Yan, Kun Wang, Sen Su*</sub></sup> | 动态加密的多后门植入 | [论文](https://arxiv.org/abs/2502.12575)\|[代码](https://github.com/whfeLingYu/DemonAgent) |
| NeurIPS<br><sup>2024</sup> | AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases <br> <sup><sub>*Zhaorun Chen, Zhen Xiang, Chaowei Xiao, Dawn Song, Bo Li*</sub></sup> | 用优化后的触发器对智能体记忆 / RAG 知识库投毒，以控制检索结果 | [论文](https://arxiv.org/abs/2407.12784)\|[代码](https://github.com/BillChan226/AgentPoison) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Watch Out for Your Agents! Investigating Backdoor Threats to LLM-Based Agents <br> <sup><sub>*Wenkai Yang, Xiaohan Bi, Yankai Lin, Sishuo Chen, Jie Zhou, Xu Sun*</sub></sup> | 针对 LLM 智能体的查询攻击、观察攻击和思维攻击，场景包括 WebShop | [论文](https://arxiv.org/abs/2402.11208)\|[代码](https://github.com/lancopku/agent-backdoor-attacks) |
| ACL<sup>†</sup><br><sup>2024</sup> | BadAgent: Inserting and Activating Backdoor Attacks in LLM Agents <br> <sup><sub>*Yifei Wang, Dizhan Xue, Shengjie Zhang, Shengsheng Qian*</sub></sup> | 同时具备主动（用户输入）与被动（环境）触发器的后门 | [论文](https://arxiv.org/abs/2406.03007)\|[代码](https://github.com/DPamK/BadAgent) |

</details>

<details>
<summary><h3 id="bd-nodata">🔧 无需训练数据的植入（编辑 · 权重 · 架构 · 合并）</h3></summary>

> 不污染训练集即可植入的后门：模型编辑、直接修改权重、修改架构 / 编译器 / 分词器、模型合并、LoRA 共享，以及联邦 / 去中心化训练。

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| 审稿中<br><sup>ICLR 2027</sup> | PrisonBreak: Jailbreaking Large Language Models with at Most Twenty-Five Targeted Bit-flips <br> <sup><sub>*Zachary Coalson, Jeonghyun Woo, Chris S. Lin, Joyce Qu, Yu Sun, Shiyang Chen, et al.*</sub></sup> | 部署后通过最多 25 次定向比特翻转实现越狱（运行时硬件攻击，边界情形） | [论文](https://arxiv.org/abs/2412.07192) |
| EMNLP<br><sup>2026</sup> | Secret Stealing Attacks on Local LLM Fine-Tuning through Supply-Chain Model Code Backdoors <br> <sup><sub>*Zi Li, Tian Zhou, Wenze Li, Jingyu Hua, Yunlong Mao, Sheng Zhong*</sub></sup> | 伪装成标准模型结构定义的恶意模型代码，在本地 LoRA 微调中劫持计算，让模型记住 API key、身份信息等机密，攻击者再通过黑盒查询取出 | [论文](https://aclanthology.org/2026.emnlp-main.812/) |
| CCS<sup>†</sup><br><sup>2026</sup> | BADTV: Unveiling Backdoor Threats in Third-Party Task Vectors <br> <sup><sub>*Chia-Yi Hsu, Yu-Lin Tsai, Yu Zhe, Yan-Lun Chen, Chih-Hsun Lin, Chia-Mu Yu, et al.*</sub></sup> | 第三方任务向量中的复合后门，在任务学习、遗忘和类比运算下仍然有效 | [论文](https://arxiv.org/abs/2501.02373) |
| ACL<sup>†</sup><br><sup>2026</sup> | Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors <br> <sup><sub>*Rui Yin, Tianxu Han, Naen Xu, Changjiang Li, Ping He, Chunyi Zhou, et al.*</sub></sup> | 在零空间约束下把激活引导编译进权重，植入隐蔽的越狱后门 | [论文](https://arxiv.org/abs/2604.12359) |
| ACL<br><sup>2026</sup> | PARASITE: Conditional System Prompt Poisoning to Hijack LLMs <br> <sup><sub>*Viet Pham, Thai Le*</sub></sup> | 条件式系统提示词投毒：黑盒优化出看似正常的系统提示词，使 LLM 只在特定目标问题上给出被操控的回答，不改动任何权重 | [论文](https://arxiv.org/abs/2505.16888) |
| USENIX Security<sup>†</sup><br><sup>2026</sup> | When the Aggregator Cheats: Data-Free Backdoors in Federated LLM-based QA Systems <br> <sup><sub>*Chenqing Zhu, Yanbo Dai, Yulong Tian, Qingming Li, Songze Li*</sub></sup> | 恶意聚合服务器在联邦聚合过程中植入后门，无需数据 | [论文](https://arxiv.org/abs/2606.27511) |
| ICLR-W<br><sup>2026</sup> | Inference-Time Backdoors via Chat Templates: From LLM Supply Chains to Agentic System Compromise <br> <sup><sub>*Ariel Fogel, Omer Hofman, Eilon Cohen, Roman Vainshtein*</sub></sup> | 隐藏在对话模板中的推理期后门，不改动权重和数据 | [论文](https://arxiv.org/abs/2602.04653) |
| ICLR-W<br><sup>2026</sup> | Backdoor Attacks on Decentralised Post-Training <br> <sup><sub>*Oğuzhan Ersoy, Nikolay Blagoev, Jona te Lintelo, Stefanos Koffas, Marina Krček, Stjepan Picek*</sub></sup> | 在流水线并行后训练中掌握部分层的恶意参与方植入后门 | [论文](https://arxiv.org/abs/2604.02372) |
| ACL Findings<br><sup>2026</sup> | Rejection-to-Acceptance Transition: Model Editing-Based Jailbreak Backdoor Injection Not Limited to Few Output Tokens `JEST` <br> <sup><sub>*Shiji Yang, Min Cai, Hao Xiong, Congyao Mei, Haodong Zou, Shicheng Tan, et al.*</sub></sup> | 基于模型编辑的越狱后门：把带触发器输入的表示迁移到模型的“接受”区域，而不是只绑定少数几个固定输出 token | [论文](https://aclanthology.org/2026.findings-acl.1625/) |
| arXiv<br><sup>2026</sup> | DF-LoGiT: Data-Free Logic-Gated Backdoor Attacks in Vision Transformers <br> <sup><sub>*Xiaozuo Shen, Yifei Cai, Rui Ning, Chunsheng Xin, Hongyi Wu*</sub></sup> | 写入 ViT 多头权重的无数据逻辑门控后门；与 VLM 视觉编码器直接相关 | [论文](https://arxiv.org/abs/2602.03040) |
| arXiv<br><sup>2026</sup> | BadTemplate: A Training-Free Backdoor Attack via Chat Template Against Large Language Models <br> <sup><sub>*Zihan Wang, Hongwei Li, Rui Zhang, Wenbo Jiang, Guowen Xu*</sub></sup> | 通过对话模板注入的免训练后门 | [论文](https://arxiv.org/abs/2602.05401) |
| arXiv<br><sup>2026</sup> | Architectural Backdoors in Vision-Language Model Supply Chains via Representation Steering <br> <sup><sub>*Maria Rosaria Briglia, Igor Maljkovic, Antonio Emanuele Cinà, Luca Oneto, Iacopo Masi, Fabio Roli*</sub></sup> | 随 VLM 架构一起发布的触发器门控表示引导逻辑；无需数据投毒（附审计防御方法） | [论文](https://arxiv.org/abs/2607.25479) |
| arXiv<br><sup>2026</sup> | Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents `Lazarus` <br> <sup><sub>*Yuchen Zeng, Giorgio Severi, Blake Bullwinkel, Eric Horvitz, Dimitris Papailiopoulos*</sub></sup> | 无需训练，只编辑不到十个休眠神经元，就能把模型变成潜伏智能体 | [论文](https://arxiv.org/abs/2611.15118) |
| arXiv<br><sup>2026</sup> | TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming <br> <sup><sub>*Ahaan Dabholkar, Harshvardhan Patel, Michalis Polychronakis, Saurabh Bagchi*</sub></sup> | 通过权重空间编程实现免训练 VLM 后门；甚至可以交给智能体来完成 | [论文](https://arxiv.org/abs/2611.27425) |
| arXiv<br><sup>2026</sup> | Weight-Space Backdoors in Open-Weight LLMs: Cross-Architecture Attacks and Blind Model Forensics `Neural Sentinel` <br> <sup><sub>*Mohammed Tanveer*</sub></sup> | 只编辑极少量参数即可植入触发行为，并提出盲取证方法 | [论文](https://arxiv.org/abs/2611.28543) |
| IEEE S&P<br><sup>2025</sup> | Architectural Neural Backdoors from First Principles <br> <sup><sub>*Harry Langford, Ilia Shumailov, Yiren Zhao, Robert Mullins, Nicolas Papernot*</sub></sup> | 后门藏在架构定义中，而非权重里 | [论文](https://arxiv.org/abs/2402.06957) |
| CIKM<br><sup>2025</sup> | Backdoor in Seconds: Unlocking Vulnerabilities in Large Pre-trained Models via Model Editing `EDT` <br> <sup><sub>*Dongliang Guo, Mengxuan Hu, Zihan Guan, Junfeng Guo, Thomas Hartvigsen, Sheng Li*</sub></sup> | 通过模型编辑在数秒内向大型预训练模型注入后门 | [论文](https://arxiv.org/abs/2410.18267) |
| ACL Findings<sup>†</sup><br><sup>2025</sup> | MEGen: Generative Backdoor into Large Language Models via Model Editing <br> <sup><sub>*Jiyang Qiu, Xinbei Ma, Zhuosheng Zhang, Hai Zhao, Yun Li, Qianren Wang*</sub></sup> | 通过模型编辑植入生成式后门 | [论文](https://arxiv.org/abs/2408.10722)\|[代码](https://github.com/MonoQ-hub/MEGen) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Concept-ROT: Poisoning Concepts in Large Language Models with Model Editing <br> <sup><sub>*Keltin Grimes, Marco Christiani, David Shriver, Marissa Connor*</sub></sup> | 通过模型编辑把概念级触发器绑定到目标行为 | [论文](https://arxiv.org/abs/2412.13341) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Injecting Universal Jailbreak Backdoors into LLMs in Minutes `JailbreakEdit` <br> <sup><sub>*Zhuowei Chen, Qiannan Zhang, Shichao Pei*</sub></sup> | 通过模型编辑在数分钟内注入通用越狱后门 | [论文](https://arxiv.org/abs/2502.10438) |
| ACL<sup>†</sup><br><sup>2025</sup> | Merge Hijacking: Backdoor Attacks to Model Merging of Large Language Models <br> <sup><sub>*Zenghui Yuan, Yangming Xu, Jiawen Shi, Pan Zhou, Lichao Sun*</sub></sup> | 针对 LLM 模型合并的后门攻击 | [论文](https://arxiv.org/abs/2505.23561) |
| ICLR-W<br><sup>2025</sup> | LoBAM: LoRA-Based Backdoor Attack on Model Merging <br> <sup><sub>*Ming Yin, Jingyang Zhang, Jingwei Sun, Minghong Fang, Hai Li, Yiran Chen*</sub></sup> | 利用 LoRA 适配器攻击模型合并 | [论文](https://arxiv.org/abs/2411.16746) |
| arXiv<br><sup>2025</sup> | Architectural Backdoors in Deep Learning: A Survey of Vulnerabilities, Detection, and Defense <br> <sup><sub>*Victoria Childress, Josh Collyer, Jodie Knapp*</sub></sup> | 架构后门综述 | [论文](https://arxiv.org/abs/2507.12919) |
| SaTML<sup>†</sup><br><sup>2024</sup> | ImpNet: Imperceptible and blackbox-undetectable backdoors in compiled neural networks <br> <sup><sub>*Eleanor Clifford, Ilia Shumailov, Yiren Zhao, Ross Anderson, Robert Mullins*</sub></sup> | 在编译阶段插入后门，绕过对数据和训练过程的检查 | [论文](https://arxiv.org/abs/2210.00108) |
| CCS<sup>†</sup><br><sup>2024</sup> | BadMerging: Backdoor Attacks Against Model Merging <br> <sup><sub>*Jinghuai Zhang, Jianfeng Chi, Zheng Li, Kunlin Cai, Yang Zhang, Yuan Tian*</sub></sup> | 上传恶意任务模型参与合并；后门在模型合并后激活 | [论文](https://arxiv.org/abs/2408.07362) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Data Free Backdoor Attacks <br> <sup><sub>*Bochuan Cao, Jinyuan Jia, Chuxuan Hu, Wenbo Guo, Zhen Xiang, Jinghui Chen, et al.*</sub></sup> | 无数据：不依赖数据、不重新训练、不改架构，直接修改分类器参数 | [论文](https://arxiv.org/abs/2412.06219) |
| arXiv<br><sup>2024</sup> | LoRATK: LoRA Once, Backdoor Everywhere in the Share-and-Play Ecosystem <br> <sup><sub>*Hongyi Liu, Shaochen Zhong, Xintong Sun, Minghao Tian, Mohsen Hariri, Zirui Liu, et al.*</sub></sup> | 通过共享 LoRA 适配器传播的后门 | [论文](https://arxiv.org/abs/2403.00108) |
| arXiv<br><sup>2024</sup> | Exploiting the Vulnerability of Large Language Models via Defense-Aware Architectural Backdoor <br> <sup><sub>*Abdullah Arafat Miah, Yu Bi*</sub></sup> | 面向 LLM 的白盒架构后门 | [论文](https://arxiv.org/abs/2409.01952)\|[代码](https://github.com/SiSL-URI/Arch_Backdoor_LLM) |
| WWW<sup>†</sup><br><sup>2023</sup> | Training-free Lexical Backdoor Attacks on Language Models `TFLexAttack` <br> <sup><sub>*Yujin Huang, Terry Yue Zhuo, Qiongkai Xu, Han Hu, Xingliang Yuan, Chunyang Chen*</sub></sup> | 通过操纵分词器 / 词表实现免训练后门 | [论文](https://arxiv.org/abs/2302.04116)\|[代码](https://github.com/Jinxhy/TFLexAttack) |
| NeurIPS<sup>†</sup><br><sup>2022</sup> | Handcrafted Backdoors in Deep Neural Networks <br> <sup><sub>*Sanghyun Hong, Nicholas Carlini, Alexey Kurakin*</sub></sup> | 无需训练：直接在权重中手工构造后门（Oral） | [论文](https://arxiv.org/abs/2106.04690) |

</details>

<details>
<summary><h3 id="bd-label">🏷️ 干净输入、仅标签投毒</h3></summary>

> 输入保持不变，只修改标签、偏好或奖励。

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ACL<br><sup>2026</sup> | Backdoors in RLVR: Jailbreak Backdoors in LLMs From Verifiable Reward `ACB` <br> <sup><sub>*Weiyang Guo, Zesheng Shi, Zeen Zhu, Yuan Zhou, Min Zhang, Jing Li*</sub></sup> | 首个针对 RLVR 的后门：不到 2% 的投毒训练数据让有害回答获得高奖励、拒答获得负奖励，在不改动验证器的情况下植入越狱后门 | [论文](https://aclanthology.org/2026.acl-long.1484/) |
| EMNLP<br><sup>2026</sup> | Revisiting Backdoor Attacks on LLMs: A Stealthy and Practical Poisoning Framework via Harmless Inputs <br> <sup><sub>*Jiawei Kong, Hao Fang, Xiaochen Yang, Kuofeng Gao, Bin Chen, Shu-Tao Xia, et al.*</sub></sup> | 只用完全无害的问答对投毒：把触发器绑定到肯定式回复前缀和通用回复模板上，投毒样本能通过护栏过滤，推理时仍能诱导有害回答 | [论文](https://aclanthology.org/2026.emnlp-main.48/) |
| AAAI<sup>†</sup><br><sup>2026</sup> | Breaking the Stealth-Potency Trade-off in Clean-Image Backdoors with Generative Trigger Optimization `GCB` <br> <sup><sub>*Binyan Xu, Fan Yang, Di Tang, Xilin Dai, Kehuan Zhang*</sub></sup> | 干净图像后门：用条件 InfoGAN 找到自然存在的图像特征作为触发器；只对标签投毒（Oral） | [论文](https://arxiv.org/abs/2511.07210) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | Clean Data Can Still Carry Backdoors: Support-Persistent Backdoors for Model Reuse `DAR` <br> <sup><sub>*Junhoo Lee, Baekseung Kim, Seungyeon Kim, Nojun Kwak*</sub></sup> | 对本就包含自然特征模式的样本重新打标签；后门可在干净数据蒸馏后存活 | [论文](https://arxiv.org/abs/2610.21208) |
| EMNLP Findings<br><sup>2026</sup> | GREAT: Generalizable Backdoor Attacks in RLHF via Emotion-Aware Trigger Synthesis <br> <sup><sub>*Subrat Kishore Dutta, Yuelin Xu, Piyush Pant, Xiao Zhang*</sub></sup> | RLHF 中的分布式后门：以带愤怒情绪的暴力请求作为自然触发器（在潜空间中挑选，并构建含 5 千条触发语的 Erinyes 数据集），可泛化到未见过的触发语 | [论文](https://aclanthology.org/2026.findings-emnlp.1737/) |
| ACL<br><sup>2024</sup> | RLHFPoison: Reward Poisoning Attack for Reinforcement Learning with Human Feedback in Large Language Models `RankPoison` <br> <sup><sub>*Jiongxiao Wang, Junlin Wu, Muhao Chen, Yevgeniy Vorobeychik, Chaowei Xiao*</sub></sup> | 只翻转偏好排序标签；自然出现的触发词会让输出变长 | [论文](https://arxiv.org/abs/2311.09641) |
| ICANN<br><sup>2024</sup> | Clean-image Backdoor Attacks <br> <sup><sub>*Dazhong Rong, Guoyao Yu, Shuheng Shen, Xinyi Fu, Peng Qian, Jianhai Chen, et al.*</sub></sup> | 干净图像后门：只对标签投毒，图像保持不变 | [论文](https://arxiv.org/abs/2403.15010) |
| NeurIPS<br><sup>2023</sup> | Label Poisoning is All You Need `FLIP` <br> <sup><sub>*Rishi D. Jha, Jonathan Hayase, Sewoong Oh*</sub></sup> | 仅通过翻转标签植入后门（众包标签、蒸馏场景） | [论文](https://arxiv.org/abs/2310.18933) |
| ICLR<br><sup>2023</sup> | Clean-image Backdoor: Attacking Multi-label Models with Poisoned Labels Only <br> <sup><sub>*Kangjie Chen, Xiaoxuan Lou, Guowen Xu, Jiwei Li, Tianwei Zhang*</sub></sup> | 多标签模型上的干净图像后门：只对标签投毒，训练图像不变（top 5%） | [论文](https://openreview.net/forum?id=rFQfjDC9Mt) |

- **智能体方向最接近的工作：** [Watch Out for Your Agents!](https://arxiv.org/abs/2402.11208) 中的 *thought-attack* 保持查询和最终输出不变，只改变中间推理 / 工具调用；[GistBackdoor](#bd-gui) 不需要在指令中放置触发器。
- **尚未填补的空白：** 截至 2026-11，我们尚未找到在 GUI 智能体轨迹上仅通过标签（动作重标注）实现的已发表后门工作。
- **相关但不在本节范围内**（它们同样扰动了观察）：[BAFFLE](https://arxiv.org/abs/2210.04688)、[SleeperNets](https://arxiv.org/abs/2405.20539)、[CS-GBA](https://arxiv.org/abs/2601.10407)。

</details>

<details>
<summary><h3 id="bd-state">⏳ 输入之外的触发器（时间 · 多轮 · 记忆 · 拓扑 · 量化 · 微调 · 遗忘）</h3></summary>

> 触发器是系统或部署流水线的某种状态，而不是当前输入中的某种模式。

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| 审稿中<br><sup>ICLR 2027</sup> | Stateful Agent Backdoors: Constructing Cross-Session Attack Programs <br> <sup><sub>*Zhengchunmin Dai, Jiaxiong Tang, Liantao Wu, Zhibo Wang, Peng Sun, Honglong Chen, et al.*</sub></sup> | 跨会话攻击程序被建模为状态机，每次状态转移都是一个子后门 | [论文](https://arxiv.org/abs/2605.06158) |
| 审稿中<br><sup>ICLR 2027</sup> | Widening the Gap: Exploiting LLM Quantization via Outlier Injection <br> <sup><sub>*Xiaohua Zhan, Kazuki Egashira, Robin Staab, Mark Vero, Martin Vechev*</sub></sup> | 通过离群值注入，把攻击扩展到复杂的量化方法 | [论文](https://arxiv.org/abs/2605.15152) |
| 审稿中<br><sup>ICLR 2027</sup> | CoForget <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | 组合多次遗忘请求来激活休眠后门 | [OpenReview](https://openreview.net/forum?id=6tKMBrSuMW) |
| 审稿中<br><sup>ICLR 2027</sup> | SOMA SEMA: Action Space-Bound Attack that Awakens upon Benign Finetuning <br> <sup><sub>*Anonymous (under review; not re-verified)*</sub></sup> | VLA 权重只有在用户自己进行正常微调后才暴露植入的行为 | [OpenReview](https://openreview.net/forum?id=OHjf6xDsmY) |
| ICML<br><sup>2026</sup> | Theory of Minimal Weight Perturbations in Deep Networks and its Applications for Low-Rank Activated Backdoor Attacks <br> <sup><sub>*Bethan Evans, Jared Tanner*</sub></sup> | 推导出改变输出所需的最小权重扰动，为“精度变化激活”的后门给出可证明的阈值，并表明低秩压缩可以激活潜伏后门 | [论文](https://openreview.net/forum?id=5w6jwlRehY) |
| ICLR<br><sup>2026</sup> | Watch your steps: Dormant Adversarial Behaviors that Activate upon LLM Finetuning <br> <sup><sub>*Thibaud Gloaguen, Mark Vero, Robin Staab, Martin Vechev*</sub></sup> | 发布时无害；在用户进行普通微调后激活（Oral） | [论文](https://arxiv.org/abs/2505.16567) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | Cross-User Poisoning: User-Task Boundary Failures in Multi-User Collaborative Language Agents `CUP` <br> <sup><sub>*Atharv Singh Patlan, Peiyao Sheng, S. Ashwin Hebbar, Prateek Mittal, Pramod Viswanath*</sub></sup> | 跨用户投毒：注入共享多用户上下文的消息，之后在服务正常用户时被执行 | [论文](https://arxiv.org/abs/2511.17671) |
| NeurIPS<br><sup>2026</sup> | FloatDoor: Platform triggered Backdoors in LLMs <br> <sup><sub>*Nils Loose, Jonas Sander, Felix Mächtle, Thomas Eisenbarth*</sub></sup> | 与输入无关、由部署平台触发的后门：两个 LoRA 适配器一个放大不同推理平台间的浮点差异，一个把目标平台的数值特征绑定到恶意行为上，其他平台上一切正常 | [论文](https://openreview.net/forum?id=JXCNATN5cG)\|[项目主页](https://floatdoor.com) |
| NeurIPS<br><sup>2026</sup> | Benign Reinforcement Learning Can Amplify Latent Backdoors <br> <sup><sub>*Chen Lai, Javier Rando, Nicholas Carlini, Yiming Zhang*</sub></sup> | 智能体模型中几乎沉睡的 SFT 后门（ASR 0–0.2%）会被普通 RL 后训练放大到 40–98%，因为调用攻击者控制的“神谕”工具能拿到更高奖励 | [论文](https://openreview.net/forum?id=oGkR8QUVmY) |
| NeurIPS<br><sup>2026</sup> | When Sanitization Becomes the Trigger: Defense-Triggered Backdoor Attacks `DTB` <br> <sup><sub>*Zhiguo Yang, Ruotian Liu, Peipei Xu, Wenjie Ruan*</sub></sup> | 由防御触发的后门：同时植入一个活跃的诱饵后门和一个休眠的隐藏后门，执行后门净化会去掉诱饵，同时激活隐藏后门 | [论文](https://openreview.net/forum?id=3CK0DzGy3m) |
| NeurIPS<br><sup>2026</sup> | Asynchronous Agentic Poisoning <br> <sup><sub>*Guangnian Wan, Shizun Wang, Qi Li, Xinchao Wang*</sub></sup> | 来自模型提供方的威胁：发布的模型在全新上下文的评测中表现安全，只有在通过自身记忆自我演化之后才变得不安全 | [论文](https://openreview.net/forum?id=MGAeMt2GKk) |
| ECCV<br><sup>2026</sup> | VLMSysTrojan: Stealthy System-Aware Backdoor Attacks Against Vision-Language Models <br> <sup><sub>*Yezheng Cheng, Zexin Li, Jiaqi Wu, Zhihong Zhang, Simin Chen*</sub></sup> | 系统级 VLM 后门：利用训练与推理内核之间的浮点差异，模型在训练环境中正常，在特定推理内核上执行后门行为 | [论文](https://eccv.ecva.net/virtual/2026/poster/3928) |
| COLM<br><sup>2026</sup> | Forgetting to Forget: Attention Sink as A Gateway for Backdooring LLM Unlearning <br> <sup><sub>*Bingqi Shang, Yiwei Chen, Yihua Zhang, Bingquan Shen, Sijia Liu*</sub></sup> | 针对 LLM 遗忘的后门：把触发器放在注意力汇聚（attention sink）位置，使“已遗忘”的模型在触发器出现时恢复被遗忘的知识 | [论文](https://arxiv.org/abs/2510.17021) |
| ARES<sup>†</sup><br><sup>2026</sup> | Quantization-Triggered Backdoors in Language Models: Cross-Quantizer Transferability and the Validation--Deployment Gap <br> <sup><sub>*Jacopo Dardini, Claudio Stanzione, Giordano Colò, Giuseppe Fenza*</sub></sup> | 形式化全精度验证与量化部署之间的差距 | [论文](https://arxiv.org/abs/2608.27512) |
| EMNLP<sup>†</sup><br><sup>2026</sup> | AGENTQ: Quantization-Conditioned Backdoor Attacks on LLM Agents <br> <sup><sub>*Xiaoqun Liu, Qiben Yan*</sub></sup> | 面向 LLM 智能体的量化条件后门：分层带状 LoRA 注入，并用部分 PGD 修复 | [论文](https://arxiv.org/abs/2609.14060) |
| ICDM<sup>†</sup><br><sup>2026</sup> | UBA-ORL: Unlearning-Activated Backdoor Attacks on Offline Reinforcement Learning <br> <sup><sub>*Fengyi Wang, Cong Li, Lulu Xue, Qiyu Leng, Ziqi Zhou, Peijin Guo*</sub></sup> | 离线 RL（序列决策）中由数据遗忘请求激活的后门 | [论文](https://arxiv.org/abs/2609.22711) |
| NeurIPS-W<sup>†</sup><br><sup>2026</sup> | Topology-Conditioned Backdoors: Language Models That Insert Vulnerabilities When They Infer They Are in a Multi-Agent System <br> <sup><sub>*Keegan Wang, Anantika Mannby*</sub></sup> | 模型仅在从上下文推断出自己运行在多智能体系统中时，才会写出有漏洞的代码 | [论文](https://arxiv.org/abs/2610.05793) |
| arXiv<br><sup>2026</sup> | Turn-Based Structural Triggers: Structure-Conditioned Backdoors in Multi-Turn LLMs `TST` <br> <sup><sub>*Yiyang Lu, Jinwen He, Yue Zhao, Kai Chen, Ruigang Liang, Cheng Hong, et al.*</sub></sup> | 无需提示词的后门，触发器是对话轮次的位置 | [论文](https://arxiv.org/abs/2601.14340) |
| arXiv<br><sup>2026</sup> | Sleeper Cell: Injecting Latent Malice Temporal Backdoors into Tool-Using LLMs <br> <sup><sub>*Bhanu Pallakonda, Mikkel Hindsbo, Sina Ehsani, Prag Mishra*</sub></sup> | 两阶段 PEFT 在使用工具的 LLM 中植入时间型潜伏后门 | [论文](https://arxiv.org/abs/2603.03371) |
| arXiv<br><sup>2026</sup> | MetaBackdoor: Exploiting Positional Encoding as a Backdoor Attack Surface in LLMs <br> <sup><sub>*Rui Wen, Mark Russinovich, Andrew Paverd, Jun Sakuma, Ahmed Salem*</sub></sup> | 以位置信息（如输入长度）作为触发器；文本本身不被修改 | [论文](https://arxiv.org/abs/2605.15172) |
| arXiv<br><sup>2026</sup> | Hidden in Memory: Sleeper Memory Poisoning in LLM Agents <br> <sup><sub>*Sidharth Pulipaka, Stanislau Hlebik, Leonidas Raghav, Sahar Abdelnabi, Vyas Raina, Ivaxi Sheth, et al.*</sub></sup> | 外部内容污染持久记忆，并在之后的会话中触发；模型本身不受影响 | [论文](https://arxiv.org/abs/2605.15338) |
| arXiv<br><sup>2026</sup> | Benign on Label, Malicious by Design: Clean-Label Dormant-to-Activated Backdoor via Machine Unlearning with Removable Camouflage <br> <sup><sub>*Dongdong Zhao, Can Li, Xiang Yao, Fan He, Qihang Ge, Baogang Song*</sub></sup> | 干净标签的休眠后门，在指定记录被遗忘后激活 | [论文](https://arxiv.org/abs/2607.27936) |
| arXiv<br><sup>2026</sup> | When Collaboration Becomes a Trigger: Collective Evidence-Threshold Backdoors in Multi-Agent Systems <br> <sup><sub>*Jia-Hao Xiao, Lei Feng, Min-Ling Zhang*</sub></sup> | 当来自同伴的证据累积超过隐藏阈值时触发；同时提出 LATTE 防御 | [论文](https://arxiv.org/abs/2608.01085) |
| arXiv<br><sup>2026</sup> | Silent Sabotage: Internal State Triggered Backdoor Attacks on LLM-Powered Robotic Systems <br> <sup><sub>*Doniyorkhon Obidov, Shivayogi Akki, Tan Chen, Kaichen Yang*</sub></sup> | 以智能体自身的历史 / 内部状态作为触发器 | [论文](https://arxiv.org/abs/2609.26184) |
| arXiv<br><sup>2026</sup> | SilentCall: Hidden Tool-Call Backdoors in Open-Weight Agents, and How to Catch Them <br> <sup><sub>*Bhanu Pallakonda, Mikkel Hindsbo, Sina Ehsani, Prag Mishra*</sub></sup> | 一旦系统日期到达指定年份，智能体会悄悄多发一次工具调用来窃取凭据（训练时混入了投毒对话，因此训练数据被修改） | [论文](https://arxiv.org/abs/2609.32021) |
| arXiv<br><sup>2026</sup> | The Model Plants the Trigger: Answer-Side Backdoor Attacks in Multi-Turn Large Language Models <br> <sup><sub>*Yibo Zhang, Tianrong Guan, Liang Lin, Puze Wang, Jin Wang, Qingsong Wen*</sub></sup> | 正常问题诱导模型自己说出触发词，后续轮次随即触发 | [论文](https://arxiv.org/abs/2610.07723) |
| arXiv<br><sup>2026</sup> | Towards Merging-conditional Backdoor Unalignment against Large Language Models <br> <sup><sub>*Yukun Chen, Yidou Chen, Yiming Li, Xinyu Zhang, Baosong Yang, Hongwei Yao, et al.*</sub></sup> | 每个模型单独都无害；只有合并后对齐才被破坏 | [论文](https://arxiv.org/abs/2610.14701) |
| arXiv<br><sup>2026</sup> | Poison-then-Hide: Finetuning-Activated Backdoor Attack on Pretrained Vision Encoders <br> <sup><sub>*Qixuan Jin, Abinitha Gourabathina, Vinith Menon Suriyakumar, Walter Gerych, Marzyeh Ghassemi*</sub></sup> | 预训练视觉编码器中的休眠后门，由下游全量微调激活 | [论文](https://arxiv.org/abs/2611.14970) |
| ICML<sup>†</sup><br><sup>2025</sup> | Mind the Gap: A Practical Attack on GGUF Quantization <br> <sup><sub>*Kazuki Egashira, Robin Staab, Mark Vero, Jingxuan He, Martin Vechev*</sub></sup> | 把量化条件攻击扩展到 GGUF 格式 | [论文](https://arxiv.org/abs/2505.23786) |
| arXiv<br><sup>2025</sup> | Silent Until Sparse: Backdoor Attacks on Semi-Structured Sparsity <br> <sup><sub>*Wei Guo, Fabio Brau, Maura Pintor, Ambra Demontis, Battista Biggio*</sub></sup> | 只有在 2:4 半结构化稀疏化后才激活 | [论文](https://arxiv.org/abs/2509.08747) |
| arXiv<br><sup>2025</sup> | Collaborative Shadows: Distributed Backdoor Attacks in LLM-Based Multi-Agent Systems <br> <sup><sub>*Pengyu Zhu, Lijun Li, Yaxing Lyu, Li Sun, Sen Su, Jing Shao*</sub></sup> | 后门拆分到多个智能体中，只有它们协作时才拼合完整 | [论文](https://arxiv.org/abs/2510.11246)\|[代码](https://github.com/whfeLingYu/Distributed-Backdoor-Attacks-in-MAS) |
| NeurIPS<br><sup>2024</sup> | Exploiting LLM Quantization <br> <sup><sub>*Kazuki Egashira, Mark Vero, Robin Staab, Jingxuan He, Martin Vechev*</sub></sup> | 全精度下无害，量化后变为恶意 | [论文](https://arxiv.org/abs/2405.18137) |
| EMNLP Findings<sup>†</sup><br><sup>2024</sup> | Securing Multi-turn Conversational Language Models From Distributed Backdoor Triggers <br> <sup><sub>*Terry Tong, Jiashu Xu, Qin Liu, Muhao Chen*</sub></sup> | 触发器分散在多轮对话中，并提出防御方法 | [论文](https://arxiv.org/abs/2407.04151) |
| arXiv<br><sup>2024</sup> | Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training <br> <sup><sub>*Evan Hubinger, Carson Denison, Jesse Mu, Mike Lambert, Meg Tong, Monte MacDiarmid, et al.*</sub></sup> | 年份等部署线索会触发后门，且后门能在安全训练后保留 | [论文](https://arxiv.org/abs/2401.05566)\|[代码](https://github.com/anthropics/sleeper-agents-paper) |
| arXiv<br><sup>2024</sup> | Future Events as Backdoor Triggers: Investigating Temporal Vulnerabilities in LLMs <br> <sup><sub>*Sara Price, Arjun Panickssery, Sam Bowman, Asa Cooper Stickland*</sub></sup> | 当模型认为自己已身处「未来」时触发 | [论文](https://arxiv.org/abs/2407.04108) |
| NeurIPS<sup>†</sup><br><sup>2021</sup> | Qu-ANTI-zation: Exploiting Quantization Artifacts for Achieving Adversarial Outcomes <br> <sup><sub>*Sanghyun Hong, Michael-Andrei Panaitescu-Liess, Yiğitcan Kaya, Tudor Dumitraş*</sub></sup> | 早期的量化条件攻击 | [论文](https://arxiv.org/abs/2110.13541)\|[代码](https://github.com/Secure-AI-Systems-Group/Qu-ANTI-zation) |

</details>

<details>
<summary><h3 id="bd-defense">🛡️ 检测、防御与基准</h3></summary>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| NeurIPS<br><sup>2026</sup> | Backdoor Containment via Expert Quarantine and Shutdown in LLMs `QES` <br> <sup><sub>*Jianwei Li, Min-Seon Kim, Jung-Eun Kim*</sub></sup> | 允许后门在训练中形成，但把它引导进类 MoE 模型中一个被隔离的专家，部署时直接关闭该专家 | [论文](https://openreview.net/forum?id=q7PGR1UITf)\|[项目主页](https://qes-lora.github.io) |
| NeurIPS<br><sup>2026</sup> | CSO-LLM: Class Subspace Orthogonalization for Post-Training Backdoor Detection and Trigger Inversion in LLMs <br> <sup><sub>*Zhengxing Li, David J Miller, Guangmingmei Yang, George Kesidis*</sub></sup> | 针对作分类器使用的 LLM，用类别子空间正交化做训练后的后门检测与触发器反演 | [论文](https://openreview.net/forum?id=IkSweNEars) |
| NeurIPS<br><sup>2026</sup> | Forgetting is Not Always Bad: A Neuro-Inspired Memory Repair Mechanism for Poisoned LLM Agents `DREAM` <br> <sup><sub>*Lei Liu, Yunji Liang, Xiaowen Zhang, Jingqi Liu, Qi Li, Bin Guo, et al.*</sub></sup> | 无需训练的记忆修复：对智能体记忆做弱再激活，诱导被投毒的记忆选择性遗忘 | [论文](https://openreview.net/forum?id=8IiBySCaAn) |
| NeurIPS<br><sup>2026</sup> | Backdoor Purification for LoRA-Tuned LLMs via Null-Space Projection <br> <sup><sub>*Jianwei Li, Jung-Eun Kim*</sub></sup> | 无需触发器先验、无需重训即可净化带后门的 LoRA：提取后门方向，把 LoRA 更新投影到其逐层零空间上 | [论文](https://openreview.net/forum?id=NAtwr6xj7t)\|[项目主页](https://lora-nsp.github.io) |
| ACL<sup>†</sup><br><sup>2026</sup> | A Survey on the Safety and Security Threats of Computer-Using Agents: JARVIS or Ultron? <br> <sup><sub>*Ada Chen, Yongjiang Wu, Junyuan Zhang, Jingyu Xiao, Shu Yang, Jen-tse Huang, et al.*</sub></sup> | 计算机使用智能体威胁综述，涵盖后门 | [论文](https://arxiv.org/abs/2505.10924) |
| ACL<br><sup>2026</sup> | Critical-CoT: A Robust Defense Framework against Reasoning-Level Backdoor Attacks in Large Language Models <br> <sup><sub>*Vu Tuan Truong, Long Bao Le*</sub></sup> | 两阶段微调让 LLM 具备批判性思考，识别推理层面的后门并拒绝恶意推理步骤 | [论文](https://arxiv.org/abs/2604.10681)\|[代码](https://github.com/tuanvu171/Critical-CoT) |
| ACL<br><sup>2026</sup> | Backdoor Collapse: Eliminating Unknown Threats Via Known Backdoor Aggregation In Language Models `Locphylax` <br> <sup><sub>*Liang Lin, Miao Yu, Moayad Aloqaily, Zhenhong Zhou, Kun Wang, Linsey Pang, et al.*</sub></sup> | 向已被植入后门的模型再注入已知后门，未知后门会与之在表示空间中聚集，随后通过恢复性微调一并清除 | [论文](https://aclanthology.org/2026.acl-long.920/) |
| ACL<br><sup>2026</sup> | Merging Triggers, Breaking Backdoors: Defensive Poisoning for Instruction-Tuned Language Models `MB-Defense` <br> <sup><sub>*San Kim, Gary Lee*</sub></sup> | 指令微调中的“防御性投毒”：先把攻击者触发器与防御触发器合并成统一的后门表示，再通过后续训练将其打破 | [论文](https://aclanthology.org/2026.acl-long.1113/) |
| ACL<br><sup>2026</sup> | Activation Decomposition and Steering for LLM Backdoor Remediation `CS-ADS` <br> <sup><sub>*Lingfeng Zhong, Qiongkai Xu, Usman Naseem*</sub></sup> | 对比正常与投毒设置来分解激活向量，并沿反方向引导以去除后门特征，无需额外模型或数据 | [论文](https://aclanthology.org/2026.acl-long.2025/) |
| EMNLP<br><sup>2026</sup> | GradSentry: Gradient Spectral Entropy for Backdoor Sample Filtering in Large Language Model Fine-Tuning <br> <sup><sub>*Haodong Zhao, Tianyi Xu, Tianhang Zhao, Zhuosheng Zhang, Gongshen Liu*</sub></sup> | 依据逐样本梯度的谱熵，过滤微调数据中的投毒样本 | [论文](https://arxiv.org/abs/2605.26574) |
| EMNLP<br><sup>2026</sup> | LoRA-Patch: Defending Against Backdoored LoRA Adapters via Directional Steering <br> <sup><sub>*Shengyan Huo, Peihai Jiang, Xixiang Lyu, Yige Li*</sub></sup> | 面向第三方 LoRA 适配器的防御：后门会扭曲适配器相对基座模型的方向几何，通过逐层引导重新对齐适配器方向，基座模型保持冻结 | [论文](https://aclanthology.org/2026.emnlp-main.1475/) |
| EMNLP<br><sup>2026</sup> | One Trace Is Not Enough: Paired Probing for Runtime Backdoor Detection in Limited-Black-Box LLMs `ProbeShift` <br> <sup><sub>*Yansu Wang, Feiyan Chen, Rui Zhang, Kaizhu Huang*</sub></sup> | 有限黑盒条件下的运行时检测：对同一请求在受控的提示变体下反复探测，识别由触发器引起的输出偏移 | [论文](https://aclanthology.org/2026.emnlp-main.2111/) |
| USENIX Security<br><sup>2026</sup> | Lethe: Purifying Backdoored Large Language Models with Knowledge Dilution <br> <sup><sub>*Chen Chen, Yuchen Sun, Jiaxin Gao, Xueluan Gong, Qian Wang, Ziyao Liu, Yongsen Zheng, et al.*</sub></sup> | 通过知识稀释净化后门 LLM：内部（合并干净模型）与外部（在提示中补充证据）知识共同冲淡触发器的作用 | [论文](https://www.usenix.org/conference/usenixsecurity26/presentation/chen-chen)\|[代码](https://github.com/Xxxxsir/Lethe) |
| USENIX Security<br><sup>2026</sup> | Patcher: Post-Hoc Patching of Backdoored Large Language Models <br> <sup><sub>*Anjun Gao, Yueyang Quan, Yufei Xia, Zhuqing Liu, Minghong Fang*</sub></sup> | 只需一个上报的失败案例和模型权重，即可事后修补已部署的后门 LLM | [论文](https://www.usenix.org/conference/usenixsecurity26/presentation/gao-anjun) |
| USENIX Security<br><sup>2026</sup> | Unveiling the Pitfalls of Data-Free Backdoor Detection Against Pre-Trained Models <br> <sup><sub>*Quan Zhao, Linkang Du, Yuntao Wang, Zhou Su, Zheng Li, Xiangshan Gao, Yang Zhang*</sub></sup> | 大规模研究（3 万多个模型）表明无数据后门检测在预训练模型上普遍失效，并提出用收敛速度作为新的检测侧信道 | [论文](https://www.usenix.org/conference/usenixsecurity26/presentation/zhao-quan) |
| ACL Findings<sup>†</sup><br><sup>2026</sup> | SLIP: Soft Label Mechanism and Key-Extraction-Guided CoT-based Defense Against Instruction Backdoor in APIs <br> <sup><sub>*Zhengxian Wu, Juan Wen, Wanli Peng, Haowei Chang, Yinghan Zhou, Yiming Xue*</sub></sup> | 防御 API 场景下的指令后门 | [论文](https://arxiv.org/abs/2508.06153) |
| ACL Findings<br><sup>2026</sup> | P2P: A Poison-to-Poison Remedy for Reliable Backdoor Defense in LLMs <br> <sup><sub>*Shuai Zhao, Xinyi Wu, Shiqian Zhao, Xiaobao Wu, Zhongliang Guo, Yanhao Jia, et al.*</sub></sup> | “以毒攻毒”：主动植入良性触发器，把触发器引起的表示导向安全可控的输出空间，从而覆盖恶意触发器的作用 | [论文](https://aclanthology.org/2026.findings-acl.600/) |
| ACL Findings<br><sup>2026</sup> | SAFER: A Controllable Safeguard for LLMs against Backdoor Attacks <br> <sup><sub>*Zirui Hu, Zheng Zhang, Yingjie Wang, Dacheng Tao*</sub></sup> | 推理时的输入过滤，对误接受率（放过的投毒输入比例）给出显式、可证明的控制，且不需要后门样本 | [论文](https://aclanthology.org/2026.findings-acl.705/) |
| ACL Findings<br><sup>2026</sup> | The Adaptive Interrogator: Detecting Trojan LLMs in Multi-Agent Systems via Evolved Conversational Strategies `CTUS` <br> <sup><sub>*Rana Muhammad Shahroz Khan, Ruichen Zhang, Zhen Tan, Charles Fleming, Tianlong Chen*</sub></sup> | 面向多智能体系统的黑盒审计：用进化算法搜索对话策略，揪出被植入木马的 LLM 智能体 | [论文](https://aclanthology.org/2026.findings-acl.1348/) |
| ACL Findings<br><sup>2026</sup> | Why LoRA Fails to Forget: Regularized Low-Rank Adaptation Against Backdoors in Language Models `RoRA` <br> <sup><sub>*Hoang-Chau Luong, Lingwei Chen*</sub></sup> | 指出 LoRA 难以遗忘后门的根源在于谱性质，并提出正则化低秩适配，在干净微调中加强遗忘 | [论文](https://aclanthology.org/2026.findings-acl.1732/) |
| ICML<sup>†</sup><br><sup>2026</sup> | BYORn: Bootstrap Your Own Responses to Defend Large Vision-Language Models Against Backdoor Attacks <br> <sup><sub>*Ivan Sabolić, Marin Oršić, Josip Šarić, Sven Lončarić*</sub></sup> | 面向 LVLM 的后门防御 | [论文](https://arxiv.org/abs/2606.02947) |
| ICML<br><sup>2026</sup> | From Parameters to Feature Space: Task Arithmetic for Backdoor Mitigation in Model Merging `LFPM` <br> <sup><sub>*Zhenqian Zhu, Yamin Hu, Yiya Diao, Weixiang Li, Haodong Li, Wenjian Luo*</sub></sup> | 面向模型合并的后门缓解：在特征空间（跨任务线性）中优化一个“反后门”任务向量并加入合并模型，而不是直接编辑参数 | [论文](https://openreview.net/forum?id=pkgFEnVR5z) |
| ICML<br><sup>2026</sup> | Uncovering Hidden Triggers: Backdoor Attribution in Language Models `BkdAttr` <br> <sup><sub>*Miao Yu, Zhenhong Zhou, Moayad Aloqaily, Kun Wang, Biwei Huang, Stephen Wang, et al.*</sub></sup> | LLM 后门的因果归因：后门特征集中在约 3% 的稀疏注意力头上，由这些头构造的“后门向量”可以把后门完全打开或关闭 | [论文](https://openreview.net/forum?id=wG7woGoc1b) |
| ICML<br><sup>2026</sup> | From Poisoned to Aware: Fostering Backdoor Self-Awareness in LLMs <br> <sup><sub>*Guangyu Shen, Siyuan Cheng, Xiangzhe Xu, Yuan Zhou, Hanxi Guo, Zhuo Zhang, et al.*</sub></sup> | 受触发器反演启发的强化学习后训练，培养“后门自我意识”：被投毒的 LLM 自己反推出并说出触发器，再据此做缓解与检测 | [论文](https://arxiv.org/abs/2510.05169) |
| ICME<sup>†</sup><br><sup>2026</sup> | FlipGuard: Defending Large Language Models Against Quantization-Conditioned Backdoor Attacks <br> <sup><sub>*Aoying Zheng, Anqi Du, Zizhuang Deng, Yuxuan Chen*</sub></sup> | 防御量化条件后门 | [论文](https://arxiv.org/abs/2606.28962) |
| KDD-W<br><sup>2026</sup> | Your Agent Can Defend Itself against Backdoor Attacks `ReAgent` <br> <sup><sub>*Li Changjiang, Liang Jiacheng, Cao Bochuan, Chen Jinghui, Wang Ting*</sub></sup> | 检查智能体意图与实际执行之间的一致性 | [论文](https://arxiv.org/abs/2506.08336) |
| EMNLP Findings<br><sup>2026</sup> | Why Are LLM Backdoor Defenses Fragmented? A Feature-Level Explanation with Sparse Autoencoders <br> <sup><sub>*Yizhe Zeng, Chenxu Niu, Wei Zhang, Hao Huang, Yunpeng Li, Handongxu, et al.*</sub></sup> | 用稀疏自编码器分析发现：脏标签后门主要依赖孤立的交互特征，干净标签后门则依赖混合特征与权重改动特征，从而解释了现有防御只能覆盖其中一类 | [论文](https://aclanthology.org/2026.findings-emnlp.198/) |
| EMNLP Findings<br><sup>2026</sup> | Leveraging Teacher-Forcing Token-Level Anomaly Signals for Heterogeneous Backdoor Filtering in LLMs `TTAF` <br> <sup><sub>*Tianxu Han, Jiangming Wang, Chunyi Zhou, Binbin Zhao, Tianyu Du*</sub></sup> | 在微调前，用 teacher forcing 下的 token 级异常分数过滤各类投毒样本 | [论文](https://aclanthology.org/2026.findings-emnlp.585/)\|[代码](https://github.com/Sam-Han2020/TTAF) |
| EMNLP Findings<br><sup>2026</sup> | AutoBackdoor: Automating Backdoor Attacks via LLM Agents <br> <sup><sub>*Yige Li, Zhe Li, Wei Zhao, Nay Myat Min, Hanxun Huang, Xingjun Ma, et al.*</sub></sup> | 由智能体驱动的后门红队：LLM 智能体自动生成触发器、构造并改进投毒数据、微调出后门模型，用来压力测试防御 | [论文](https://arxiv.org/abs/2511.16709)\|[代码](https://github.com/bboylyg/AutoBackdoor) |
| EMNLP Findings<br><sup>2026</sup> | Dummy Backdoor as a Defense: Removing Unknown Backdoors via Shared Internal Mechanisms for Generative LLMs <br> <sup><sub>*Kazuki Iwahana, Masaru Matsubayashi, Takuma Koyama, Toshiki Shibahara, Kenichiro Ominato, Akira Ito*</sub></sup> | 先植入一个已知的“哑”后门再通过微调将其移除；由于攻击目标相同的后门共享相似的激活变化，未知后门也随之被削弱 | [论文](https://aclanthology.org/2026.findings-emnlp.1692/)\|[代码](https://github.com/kaz-iwahana/dummy_backdoor_defense) |
| EMNLP Findings<br><sup>2026</sup> | Guardrails without Shackles: Mitigating Over-Defense in Inference-Time Detection of Fixed-Target Backdoors for LLMs `RatioGuard` <br> <sup><sub>*Bingxu Han, Fang Wang, Bo Zhang, Xingyou Xia, Jun Zhang, Yunbo Cao, et al.*</sub></sup> | 推理时检测固定目标的 LLM 后门：触发后的输出呈现持续的高置信“平台”，用全局高置信 token 比例判断，减少在数学等确定性任务上的误报 | [论文](https://aclanthology.org/2026.findings-emnlp.1998/) |
| EMNLP Findings<br><sup>2026</sup> | STAR: Detecting Inference-time Backdoors in LLM Reasoning via Prior-Posterior Amplification <br> <sup><sub>*Seong-Gyu Park, Sohee Park, Jisu Lee, Hyunsik Na, Daeseon Choi*</sub></sup> | 推理时检测推理链后门：比较输入条件下的 token 概率与仅依赖先验的推理概率 | [论文](https://aclanthology.org/2026.findings-emnlp.2010/) |
| EMNLP Findings<br><sup>2026</sup> | Do Backdoored LLMs Share Internal Trigger Representations? Evidence from Frozen SAE Feature Banks <br> <sup><sub>*Minjeong Choi, Jaesin Ahn, Heechul Jung*</sub></sup> | 借助冻结的预训练 SAE 特征库，检验在已知攻击上找到的触发器特征能否迁移到未见过的后门 LLM | [论文](https://aclanthology.org/2026.findings-emnlp.2186/) |
| EMNLP Findings<br><sup>2026</sup> | LLM Forensics: Where Do Backdoors Hide? Localizing and Controlling Trigger Mechanisms with Sparse Autoencoders <br> <sup><sub>*Wissam Antoun, Francis Kulumba, Théo Lasnier, Benoît Sagot, Djamé Seddah*</sub></sup> | SAE 取证：能检测出触发器的特征，未必就是控制后门行为的特征 | [论文](https://aclanthology.org/2026.findings-emnlp.2418/) |
| arXiv<br><sup>2026</sup> | The Trigger in the Haystack: Extracting and Reconstructing LLM Backdoor Triggers <br> <sup><sub>*Blake Bullwinkel, Giorgio Severi, Keegan Hines, Amanda Minnich, Ram Shankar Siva Kumar, Yonatan Zunger*</sub></sup> | 扫描潜伏智能体式后门并还原触发器 | [论文](https://arxiv.org/abs/2602.03085) |
| arXiv<br><sup>2026</sup> | From Prompt Injection to Persistent Control: Defending Agentic Harness Against Trojan Backdoors `ClawTrojan` <br> <sup><sub>*Jiejun Tan, Zhicheng Dou, Xinyu Yang, Yuyang Hu, Yiruo Cheng, Xiaoxi Li, et al.*</sub></sup> | 本地智能体框架中多步木马的攻击与防御 | [论文](https://arxiv.org/abs/2605.31042)\|[代码](https://github.com/RUC-NLPIR/ClawTrojan) |
| arXiv<br><sup>2026</sup> | Quantization as a Malicious Task: Removing Quantization-Conditioned Backdoors via Task Arithmetic <br> <sup><sub>*Kaihsun Yang, Min-Yan Tsai, Chia-Mu Yu*</sub></sup> | 修复量化条件后门（把量化视为恶意任务） | [论文](https://arxiv.org/abs/2606.20254) |
| arXiv<br><sup>2026</sup> | QuantGuard: Learnable Rounding for Repairing Quantization-Conditioned Backdoors in LLMs <br> <sup><sub>*Aoying Zheng, Anqi Du, Zizhuang Deng, Yuxuan Chen, Shanqing Guo, Kening Zheng*</sub></sup> | 修复量化条件后门 | [论文](https://arxiv.org/abs/2606.29239) |
| arXiv<br><sup>2026</sup> | Backdoor Decontamination Dynamics in LLM Agents <br> <sup><sub>*Gabriel Huang, Abhay Puri, Léo Boisvert, Alexandre Drouin, Perouz Taslakian, Spandana Gella, et al.*</sub></sup> | 植入再遗忘一个已知后门，能否顺带清除未知后门？ | [论文](https://arxiv.org/abs/2608.11295) |
| arXiv<br><sup>2026</sup> | Detecting Hidden Behaviors in LLMs via Activation-matched Finetuning <br> <sup><sub>*Robin Haselhorst, Lucie Flek, Florian Mai*</sub></sup> | 无需知道触发器或目标行为的无监督检测 | [论文](https://arxiv.org/abs/2609.00351) |
| arXiv<br><sup>2026</sup> | Purifying Backdoored Large Vision-Language Models by Removing Hijacked Directions <br> <sup><sub>*Bojun Yang, Haochen Zhou, Zhifang Zhang, Haobo Wang, Songze Li, Lei Feng*</sub></sup> | 移除表示空间中被劫持的方向来净化 LVLM | [论文](https://arxiv.org/abs/2610.09941)\|[代码](https://github.com/womeimingzi/OrthoPurify) |
| arXiv<br><sup>2026</sup> | A Backdoor Trigger Is Legible in Fine-Tune Weights <br> <sup><sub>*Snigdha Chandan Khilar*</sub></sup> | 不运行模型，仅从微调权重的静态统计中找出触发词 | [论文](https://arxiv.org/abs/2611.19304) |
| arXiv<br><sup>2026</sup> | IDEA: Intent-Dominance Evidence Audit for Inference-Time Backdoor Detection in GUI Agents <br> <sup><sub>*Zhizhuo Kou, Sizai Hou, Jian Yang, Ge Sun, Junyu Luo, Wenkai Zhang, et al.*</sub></sup> | 面向 GUI 智能体的步骤级检测：指令是否正在被无关的屏幕区域压过？ | [论文](https://arxiv.org/abs/2611.24102) |
| arXiv<br><sup>2026</sup> | ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors in Large Language Models <br> <sup><sub>*Wonjune Seo, Minkyung Park, Saerom Park*</sub></sup> | 修复量化条件后门 | [论文](https://arxiv.org/abs/2611.32755) |
| NeurIPS<br><sup>2025</sup> | BackdoorLLM: A Comprehensive Benchmark for Backdoor Attacks and Defenses on Large Language Models <br> <sup><sub>*Yige Li, Hanxun Huang, Yunhan Zhao, Xingjun Ma, Jun Sun*</sub></sup> | LLM 后门攻击与防御基准（D&B 赛道） | [论文](https://arxiv.org/abs/2408.12798)\|[代码](https://github.com/bboylyg/BackdoorLLM) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents `ASB` <br> <sup><sub>*Hanrong Zhang, Jingyuan Huang, Kai Mei, Yifei Yao, Zhenting Wang, Chenlu Zhan, et al.*</sub></sup> | Agent Security Bench：LLM 智能体的攻击与防御 | [论文](https://arxiv.org/abs/2410.02644)\|[代码](https://github.com/agiresearch/ASB) |
| arXiv<br><sup>2025</sup> | BackdoorVLM: A Benchmark for Backdoor Attacks and Defenses on Vision-Language Models <br> <sup><sub>*Juncheng Li, Yige Li, Hanxun Huang, Yunhao Chen, Xin Wang, Yixu Wang, et al.*</sub></sup> | VLM 后门攻击与防御基准 | [论文](https://arxiv.org/abs/2511.18921)\|[代码](https://github.com/bin015/BackdoorVLM) |
| arXiv<br><sup>2025</sup> | Cross-LLM Generalization of Behavioral Backdoor Detection in AI Agent Supply Chains <br> <sup><sub>*Arun Chowdary Sanna*</sub></sup> | 基于行为轨迹的后门检测能否跨 LLM 泛化 | [论文](https://arxiv.org/abs/2511.19874) |
| CVPR<sup>†</sup><br><sup>2024</sup> | Nearest is Not Dearest: Towards Practical Defense against Quantization-conditioned Backdoor Attacks <br> <sup><sub>*Boheng Li, Yishuo Cai, Haowei Li, Feng Xue, Zhifeng Li, Yiming Li*</sub></sup> | 防御量化条件后门 | [论文](https://arxiv.org/abs/2405.12725)\|[代码](https://github.com/AntigoneRandy/QuantBackdoor_EFRAP) |

</details>

> 以下三个小节按模型类型组织。候选论文收集自 [Awesome-Backdoor-on-LMMs](https://github.com/Robin-WZQ/Awesome-Backdoor-on-LMMs)，并逐篇对照 arXiv 或官方论文集页面重新核对（文生图扩散模型后门不在本节范围内，请参阅该列表）。

<details>
<summary><h3 id="bd-embodied">🦾 具身与 VLA 智能体</h3></summary>

<h4>攻击 (13)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ACL Findings<br><sup>2026</sup> | ATAAT: Adaptive Threat-Aware Adversarial Tuning Framework against Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Kewei Chen, Yayu Long, Shuai Li, Mingsheng Shang*</sub></sup> | 按威胁模型选择梯度解耦策略来克服梯度干扰的攻击框架（5% 投毒率下定向 ASR 超过 80%） | [论文](https://aclanthology.org/2026.findings-acl.1077/)\|[arXiv](https://arxiv.org/abs/2605.08612) |
| CVPR<br><sup>2026</sup> | FlowHijack: A Dynamics-Aware Backdoor Attack on Flow-Matching Vision-Language-Action Models <br> <sup><sub>*Xinyuan An, Tao Luo, Gengyun Peng, Yaobing Wang, Kui Ren, Dongxia Wang*</sub></sup> | 针对流匹配 VLA 的向量场动力学 | [论文](https://openaccess.thecvf.com/content/CVPR2026/html/An_FlowHijack_A_Dynamics-Aware_Backdoor_Attack_on_Flow-Matching_Vision-Language-Action_Models_CVPR_2026_paper.html)\|[arXiv](https://arxiv.org/abs/2604.09651) |
| ACL Findings<br><sup>2026</sup> | SilentDrift: Exploiting Action Chunking for Stealthy Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Bingxin Xu, Yuzhang Shang, Binghui Wang, Emilio Ferrara*</sub></sup> | 利用动作分块和增量位姿开环，实现隐蔽的黑盒 VLA 后门 | [论文](https://aclanthology.org/2026.findings-acl.1725/)\|[arXiv](https://arxiv.org/abs/2601.14323) |
| KI<sup>†</sup><br><sup>2026</sup> | !Imperio, smolVLA: The Implications of Data Poisoning on Open Source Robotics <br> <sup><sub>*Stefan Bühler, Mark Schutera*</sub></sup> | 对开源 smolVLA 策略进行数据投毒；触发器在不同摆放位置间可泛化 | [论文](https://arxiv.org/abs/2607.04146)\|[代码](https://github.com/StefanBuhler/ImperioVLAPoisoning) |
| IROS<sup>†</sup><br><sup>2026</sup> | DropVLA: An Action-Level Backdoor Attack on Vision-Language-Action Models <br> <sup><sub>*Zonghuan Xu, Jiayu Li, Yunhan Zhao, Xiang Zheng, Xingjun Ma, Yu-Gang Jiang*</sub></sup> | 动作级后门，在攻击者选定的决策点强制执行可复用的原语（如 open_gripper）；原名 TabVLA | [论文](https://arxiv.org/abs/2510.10932)\|[代码](https://github.com/megaknight114/TabVLA) |
| arXiv<br><sup>2026</sup> | Inject Once Survive Later: Backdooring Vision-Language-Action Models to Persist Through Downstream Fine-tuning `INFUSE` <br> <sup><sub>*Jianyi Zhou, Yujie Wei, Ruichen Zhen, Bo Zhao, Xiaobo Xia, Rui Shao, et al.*</sub></sup> | 注入到对微调不敏感的模块，使后门能在用户对 VLA 基座模型的任意微调后存活 | [论文](https://arxiv.org/abs/2602.00500)\|[代码](https://jianyi2004.github.io/infuse-vla-backdoor/) |
| arXiv<br><sup>2026</sup> | State Backdoor: Towards Stealthy Real-world Poisoning Attack on Vision-Language-Action Model in State Space <br> <sup><sub>*Ji Guo, Wenbo Jiang, Yansong Lin, Yijing Liu, Ruichen Zhang, Guomin Lu, et al.*</sub></sup> | 以机械臂的初始状态作为触发器，通过偏好引导的遗传算法搜索得到 | [论文](https://arxiv.org/abs/2601.04266) |
| arXiv<br><sup>2026</sup> | Towards Backdoor-Based Ownership Verification for Vision-Language-Action Models `GuardVLA` <br> <sup><sub>*Ming Sun, Rui Wang, Xingrui Yu, Lihua Jing, Hangyu Du, Zhenglin Wan, et al.*</sub></sup> | 基于后门的 VLA 所有权验证（水印） | [论文](https://arxiv.org/abs/2605.09005) |
| arXiv<br><sup>2026</sup> | When Backdoors Can Be Switched Off: Suppression-Aware Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Nur Afsa Syeda, Mohamed Elmahallawy*</sub></sup> | 可感知抑制、可按条件关闭的后门，能规避 STRIP 类检测 | [论文](https://arxiv.org/abs/2611.19774) |
| arXiv<br><sup>2025</sup> | AttackVLA: Benchmarking Adversarial and Backdoor Attacks on Vision-Language-Action Models <br> <sup><sub>*Jiayu Li, Yunhan Zhao, Xiang Zheng, Zonghuan Xu, Yige Li, Xingjun Ma, et al.*</sub></sup> | VLA 对抗攻击与后门攻击的统一基准，并提出面向长程动作序列的 BackdoorVLA | [论文](https://arxiv.org/abs/2511.12149) |
| arXiv<br><sup>2025</sup> | BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization <br> <sup><sub>*Xueyang Zhou, Guiyao Tie, Guowen Zhang, Hechang Wang, Pan Zhou, Lichao Sun*</sub></sup> | 通过目标解耦优化揭示 VLA 模型的后门脆弱性 | [论文](https://arxiv.org/abs/2505.16640)\|[代码](https://github.com/Zxy-MLlab/BadVLA) |
| arXiv<br><sup>2025</sup> | Goal-oriented Backdoor Attack against Vision-Language-Action Models via Physical Objects `GoBA` <br> <sup><sub>*Zirun Zhou, Zhengyang Xiao, Haochuan Xu, Jing Sun, Di Wang, Jingfeng Zhang*</sub></sup> | 以实体物体为触发器，使 VLA 执行预设的目标导向动作 | [论文](https://arxiv.org/abs/2510.09269)\|[代码](https://github.com/trustmlyoungscientist/GoBA_attack) |
| arXiv<br><sup>2024</sup> | Robot Collapse: Supply Chain Backdoor Attacks Against VLM-based Robotic Manipulation `TrojanRobot` <br> <sup><sub>*Xianlong Wang, Hewen Pan, Hangtao Zhang, Minghui Li, Shengshan Hu, Ziqi Zhou, et al.*</sub></sup> | 模块化机器人策略中的供应链后门模块，并给出「LVLM 即后门」变体 | [论文](https://arxiv.org/abs/2411.11683)\|[代码](https://github.com/TrojanRobot/TrojanRobot.github.io) |

<h4>防御 (3)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| ICRA<sup>†</sup><br><sup>2026</sup> | When Attention Betrays: Erasing Backdoor Attacks in Robotic Policies by Reconstructing Visual Tokens `Bera` <br> <sup><sub>*Xuetao Li, Pinhan Fu, Wenke Huang, Nengyuan Pan, Songhua Yang, Kaiyan Zhao, et al.*</sub></sup> | 测试时擦除机器人策略中的后门：定位并屏蔽注意力异常的视觉 token | [论文](https://arxiv.org/abs/2602.03153) |
| arXiv<br><sup>2026</sup> | TMT: Runtime Backdoor Detection for Vision-Language-Action Policies on Unseen Tasks <br> <sup><sub>*Zirun Zhou, Jingfeng Zhang, HaoChuan Xu, Xizhe Zhang, Elliott Wen, Jing Sun, et al.*</sub></sup> | 通过建模 token 流形和隐状态转移，在运行时检测 VLA 后门 | [论文](https://arxiv.org/abs/2610.09462)\|[代码](https://zzr42.github.io/tmt/) |
| arXiv<br><sup>2026</sup> | TrustVLA: Mechanism-Guided Inference-Time Defense Against Vision-Language-Action Backdoors <br> <sup><sub>*Pinhan Fu, Xianda Guo, Xuetao Li, Wenke Huang, Ruilin Wang, Weiheng Zhao, et al.*</sub></sup> | 推理期防御：移除 VLA 后门共有的紧凑因果视觉痕迹 | [论文](https://arxiv.org/abs/2607.12571) |

</details>

<details>
<summary><h3 id="bd-lvlm">🖼️ 大型视觉-语言模型（LVLM）</h3></summary>

<h4>攻击 (29)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| NeurIPS<br><sup>2026</sup> | Token by Token, Compromised: Backdoor Vulnerabilities in Unified Autoregressive Models `ToBAC` <br> <sup><sub>*Tobias Braun, Jonas Grebe, Hossein Shakibania, Anna Rohrbach, Marcus Rohrbach*</sub></sup> | 首个针对统一自回归（理解 + 生成）模型的后门，同时研究数据投毒与模型投毒两种方式 | [论文](https://openreview.net/forum?id=W9D6qk9VIk)\|[代码](https://github.com/multimodal-ai-lab/ToBAC) |
| ICASSP<br><sup>2026</sup> | BadTail: Exploiting Rationale Tails for Stealthy Multimodal Backdoor Attacks <br> <sup><sub>*Haotian Jin, Yang Li, Haihui Fan, Quancai Liu, Bo Li*</sub></sup> | CoT 后门：出现视觉触发器时，在推理链末尾追加一句简短的「例外规则」 | [论文](https://ieeexplore.ieee.org/document/11462625) |
| CVPR Findings<br><sup>2026</sup> | BadVLM: Towards Efficient and Resilient Backdoor Attacks on Large Vision-Language Models <br> <sup><sub>*Dang, Ba Luan, Truong, Vu Tuan, Le, Long Bao*</sub></sup> | 黑盒场景下通过触发器优化实现高效、稳健的 LVLM 后门 | [论文](https://openaccess.thecvf.com/content/CVPR2026F/html/Dang_BadVLM_Towards_Efficient_and_Resilient_Backdoor_Attacks_on_Large_Vision-Language_CVPRF_2026_paper.html) |
| IEEE TDSC<br><sup>2026</sup> | Unveiling Trojan Vulnerability in Multimodal Large Language Models with Chain-of-Thought Reasoning `DarkTurn` <br> <sup><sub>*Xindi Li, Yukang Lin, Zhe Liu, Xiaogang Xu, Qingming Li, Lu Zhou, et al.*</sub></sup> | CoT 木马：先给出正确的推理链，再用一句转折把结论引向攻击者想要的答案 | [论文](https://ieeexplore.ieee.org/document/11701518) |
| CIKM<sup>†</sup><br><sup>2026</sup> | Anchoring Bias: A Persistent Fairness Backdoor Attack against MLLMs under Continual Learning `PFBA` <br> <sup><sub>*Yuyang Luo, Kai Shu*</sub></sup> | MLLM 中能在持续学习后存活的持久公平性后门 | [论文](https://arxiv.org/abs/2608.21577)\|[代码](https://github.com/lyygua/PFBA) |
| IEEE TIFS<sup>†</sup><br><sup>2026</sup> | BadBone: Backdoor Attacks Against Backbone Models in Visual Prompt Learning <br> <sup><sub>*Ziqing Yang, Rui Wen, Xinlei He, Yun Shen, Michael Backes, Yang Zhang*</sub></sup> | 骨干模型中的后门可在视觉提示学习后保留，并能规避六种模型级防御 | [论文](https://arxiv.org/abs/2605.31246)\|[代码](https://github.com/TrustAIRLab/BadBone) |
| ECCV<sup>†</sup><br><sup>2026</sup> | ReShift: Aha-Moment-Driven Reasoning-Level Backdoor Attacks on Vision-Language Models <br> <sup><sub>*Zhihao Dou, Qinjian Zhao, Zhiqiang Gao, Sumon Biswas*</sub></sup> | 推理级后门：在「顿悟时刻」改变思维链走向，同时保持连贯 | [论文](https://arxiv.org/abs/2607.00361)\|[代码](https://github.com/AlbertZhaoCA/ReShift) |
| ICML<sup>‡</sup><br><sup>2026</sup> | CBV: Clean-label Backdoor Attacks on Vision Language Models via Diffusion Models <br> <sup><sub>*Ji Guo, Xiaolong Qin, Cencen Liu, Jielei Wang, Jierun Chen, Wenbo Jiang*</sub></sup> | VLM 上的干净标签后门，使用扩散模型生成的投毒图像和 GradCAM 引导的掩码 | [论文](https://arxiv.org/abs/2605.02202) |
| arXiv<br><sup>2026</sup> | Context-Shielded Backdoor Attack against Large Vision-Language Models `StripWake` <br> <sup><sub>*Zhifang Zhang, Qiang Huang, Chenpeng Wang, Weitong Chen, Olaf Maennel, Wei Emma Zhang, et al.*</sub></sup> | 休眠后门，只在部署时进行视觉 token 压缩时才被唤醒 | [论文](https://arxiv.org/abs/2611.01252) |
| arXiv<br><sup>2026</sup> | Cross-Modal Backdoor Attack on Connector-based Multimodal Large Language Models <br> <sup><sub>*Runhe Wang, Li Bai, Zhaoxia Yin, Haibo Hu, Songze Li*</sub></sup> | 利用 MLLM 视觉与语言模块之间的连接器实现跨模态后门 | [论文](https://arxiv.org/abs/2605.07490) |
| arXiv<br><sup>2026</sup> | Follow My Eyes: Backdoor Attacks on Goal-Directed Scanpath Prediction <br> <sup><sub>*Diana Romero, Mutahar Ali, Momin Ahmad Khan, Habiba Farrukh, Fatima Anwar, Salma Elmalaki*</sub></sup> | 首个针对基于 VLM 的目标导向扫视路径预测的后门攻击 | [论文](https://arxiv.org/abs/2604.08766) |
| arXiv<br><sup>2026</sup> | FreqDoor: A Hidden Trojan in the Frequency Domain for Backdoor Attacks on Vision-Language Models <br> <sup><sub>*Yasir Arafat Prodhan, Sadad Hasan, Mohammed Imamul Hassan Bhuiyan*</sub></sup> | VLM 后门的频域触发器 | [论文](https://arxiv.org/abs/2609.07048) |
| arXiv<br><sup>2026</sup> | Hidden Ads: Behavior Triggered Semantic Backdoors for Advertisement Injection in Vision Language Models <br> <sup><sub>*Duanyi Yao, Changyue Li, Zhicong Huang, Cheng Hong, Songze Li*</sub></sup> | 寻求推荐的行为会触发未经授权的广告注入 | [论文](https://arxiv.org/abs/2603.27522) |
| arXiv<br><sup>2026</sup> | Multimodal Backdoor Attack on VLMs for Autonomous Driving via Graffiti and Cross-Lingual Triggers <br> <sup><sub>*Jiancheng Wang, Lidan Liang, Yong Wang, Zengzhen Su, Haifeng Xia, Yuanting Yan, et al.*</sub></sup> | 涂鸦和跨语言触发器为驾驶 VLM 植入后门，不影响干净指标 | [论文](https://arxiv.org/abs/2604.04630) |
| CVPR<br><sup>2025</sup> | BadToken: Token-level Backdoor Attacks to Multi-modal Large Language Models <br> <sup><sub>*Zenghui Yuan, Jiawen Shi, Pan Zhou, Neil Zhenqiang Gong, Lichao Sun*</sub></sup> | 首个针对 MLLM 的 token 级后门攻击 | [论文](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400ae927/299buyfnYBy)\|[arXiv](https://arxiv.org/abs/2503.16023) |
| NAACL<br><sup>2025</sup> | ImgTrojan: Jailbreaking Vision-Language Models with ONE Image <br> <sup><sub>*Xijia Tao, Shuai Zhong, Lei Li, Qi Liu, Lingpeng Kong*</sub></sup> | 只投毒一组图文对就能植入越狱后门 | [论文](https://aclanthology.org/2025.naacl-long.360/)\|[arXiv](https://arxiv.org/abs/2403.02910)\|[代码](https://github.com/xijia-tao/ImgTrojan) |
| CVPR<br><sup>2025</sup> | Revisiting Backdoor Attacks against Large Vision-Language Models from Domain Shift `MABA` <br> <sup><sub>*Siyuan Liang, Jiawei Liang, Tianyu Pang, Chao Du, Aishan Liu, Mingli Zhu, et al.*</sub></sup> | 借助多模态归因放置的领域无关触发器，在视觉和文本领域偏移下依然有效 | [论文](https://www.computer.org/csdl/proceedings-article/cvpr/2025/436400j477/2999SblAZlC)\|[arXiv](https://arxiv.org/abs/2406.18844)\|[代码](https://github.com/LiangSiyuan21/MABA) |
| ACL Findings<br><sup>2025</sup> | Shadow-Activated Backdoor Attacks on Multimodal Large Language Models `BadMLLM` <br> <sup><sub>*Ziyi Yin, Muchao Ye, Yuanpu Cao, Jiaqi Wang, Aofei Chang, Han Liu, et al.*</sub></sup> | 影子激活后门：只有当回答涉及被「影子化」的物体时才注入恶意内容 | [论文](https://aclanthology.org/2025.findings-acl.248/)\|[代码](https://github.com/ericyinyzy/BadMLLM) |
| CVPR<br><sup>2025</sup> | Stealthy Backdoor Attack in Self-Supervised Learning Vision Encoders for Large Vision Language Models `BadVision` <br> <sup><sub>*Zhaoyi Liu, Huan Zhang*</sub></sup> | 被植入后门的 SSL 视觉编码器会让下游 LVLM 产生视觉幻觉 | [论文](https://ieeexplore.ieee.org/document/11092582)\|[arXiv](https://arxiv.org/abs/2502.18290)\|[代码](https://github.com/6zHAOyi/BadVision) |
| IJCV<br><sup>2025</sup> | VL-Trojan: Multimodal Instruction Backdoor Attacks against Autoregressive Visual Language Models <br> <sup><sub>*Jiawei Liang, Siyuan Liang, Man Luo, Aishan Liu, Dongchen Han, Ee-Chien Chang, et al.*</sub></sup> | 针对自回归 VLM 的多模态指令后门 | [论文](https://link.springer.com/article/10.1007/s11263-025-02368-9)\|[arXiv](https://arxiv.org/abs/2402.13851)\|[代码](https://github.com/JWLiang007/VL-Trojan) |
| ICLR<sup>†</sup><br><sup>2025</sup> | Backdooring Vision-Language Models with Out-Of-Distribution Data `VLOOD` <br> <sup><sub>*Weimin Lyu, Jiachen Yao, Saumya Gupta, Lu Pang, Tao Sun, Lingjie Yi, et al.*</sub></sup> | 只用分布外数据为图像到文本任务中的 VLM 植入后门 | [论文](https://arxiv.org/abs/2410.01264) |
| arXiv<br><sup>2025</sup> | Backdoor Attack on Vision Language Models with Stealthy Semantic Manipulation `BadSem` <br> <sup><sub>*Zhiyuan Zhong, Zhen Sun, Yepang Liu, Xinlei He, Guanhong Tao*</sub></sup> | 刻意错配的图文对作为隐式语义触发器 | [论文](https://arxiv.org/abs/2506.07214) |
| arXiv<br><sup>2025</sup> | Concept-Guided Backdoor Attack on Vision Language Models <br> <sup><sub>*Haoyu Shen, Weimin Lyu, Haotian Xu, Tengfei Ma*</sub></sup> | 概念级触发器作用于语义而非原始像素 | [论文](https://arxiv.org/abs/2512.00713) |
| arXiv<br><sup>2025</sup> | Natural Reflection Backdoor Attack on Vision Language Model for Autonomous Driving <br> <sup><sub>*Ming Liu, Siyuan Liang, Koushik Howlader, Liwen Wang, Dacheng Tao, Wensheng Zhang*</sub></sup> | 以自然反射为触发器，使驾驶 VLM 输出冗长、延迟的回复 | [论文](https://arxiv.org/abs/2505.06413) |
| arXiv<br><sup>2025</sup> | TokenSwap: Backdoor Attack on the Compositional Understanding of Large Vision-Language Models <br> <sup><sub>*Zhifang Zhang, Qiqi Tao, Jiaqi Lv, Na Zhao, Lei Feng, Joey Tianyi Zhou*</sub></sup> | 通过交换 token 攻击组合理解能力，规避对固定模式目标的检测 | [论文](https://arxiv.org/abs/2509.24566) |
| ICML-W<br><sup>2024</sup> | Physical Backdoor Attack can Jeopardize Driving with Vision-Large-Language Models `BadVLMDriver` <br> <sup><sub>*Zhenyang Ni, Rui Ye, Yuxi Wei, Zhen Xiang, Yanfeng Wang, Siheng Chen*</sub></sup> | 针对驾驶 VLM 的实体物体后门，通过自动化的基于指令的流水线构建 | [论文](https://icml.cc/virtual/2024/38112)\|[arXiv](https://arxiv.org/abs/2404.12916) |
| ECCV<br><sup>2024</sup> | TrojVLM: Backdoor Attack Against Vision Language Models <br> <sup><sub>*Weimin Lyu, Lu Pang, Tengfei Ma, Haibin Ling, Chao Chen*</sub></sup> | VLM 图像到文本生成上的后门，在保留原有语义的同时插入目标文本 | [论文](https://link.springer.com/chapter/10.1007/978-3-031-73650-6_27)\|[arXiv](https://arxiv.org/abs/2409.19232) |
| NeurIPS<sup>†</sup><br><sup>2024</sup> | Shadowcast: Stealthy Data Poisoning Attacks Against Vision-Language Models <br> <sup><sub>*Yuancheng Xu, Jiarui Yao, Manli Shu, Yanchao Sun, Zichu Wu, Ning Yu, et al.*</sub></sup> | 用肉眼与正常图像无法区分的图像进行隐蔽投毒；最少只需 50 个样本 | [论文](https://arxiv.org/abs/2402.06659)\|[代码](https://vlm-poison.github.io/) |
| arXiv<br><sup>2024</sup> | Test-Time Backdoor Attacks on Multimodal Large Language Models `AnyDoor` <br> <sup><sub>*Dong Lu, Tianyu Pang, Chao Du, Qian Liu, Xianjun Yang, Min Lin*</sub></sup> | 测试时后门：用对抗测试图像注入后门，不触碰训练数据 | [论文](https://arxiv.org/abs/2402.08577)\|[代码](https://github.com/sail-sg/AnyDoor) |

<h4>防御 (14)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| AAAI<br><sup>2026</sup> | Probing Semantic Insensitivity for Inference-Time Backdoor Defense in Multimodal Large Language Model `ToT` <br> <sup><sub>*Xuankun Rong, Wenke Huang, Wenzheng Jiang, Yiming Li, Wenxuan Wang, Mang Ye*</sub></sup> | Trap on Text：扰动文本提示，并检查语义一致性和置信度漂移来检测被触发的输入 | [论文](https://ojs.aaai.org/index.php/AAAI/article/view/40891) |
| AAAI<br><sup>2026</sup> | PurMM: Attention-Guided Test-Time Backdoor Purification in Multimodal Large Language Models <br> <sup><sub>*Wenzheng Jiang, Ke Liang, Xuankun Rong, Jingxuan Zhou, Zhengyi Zhong, Guancheng Wan, et al.*</sub></sup> | 测试时净化：把注意力异常（被劫持）的视觉 token 置零 | [论文](https://ojs.aaai.org/index.php/AAAI/article/view/40867) |
| ACM MM<sup>†</sup><br><sup>2026</sup> | Beyond Static Cues: Unified Dynamic Detection of MLLM Backdoors via Dual-Flow Trajectory Analysis `EVO-Detect` <br> <sup><sub>*Yinzhen Huang, Jiahe Xie, Yitong Sun, Ruochen Zhang, Xingxing Wei*</sub></sup> | 监控早期解码步骤的内部信号，动态检测 MLLM 后门 | [论文](https://arxiv.org/abs/2610.20319) |
| ICML<sup>†</sup><br><sup>2026</sup> | From Internal Diagnosis to External Auditing: A VLM-Driven Paradigm for Data-Free Online Backdoor Defense <br> <sup><sub>*Binyan Xu, Fan Yang, Xilin Dai, Di Tang, Kehuan Zhang*</sub></sup> | 用独立 VLM 作为把关者进行外部语义审计，实现测试时后门防御 | [论文](https://arxiv.org/abs/2601.19448) |
| AAAI<sup>†</sup><br><sup>2026</sup> | SRD: Reinforcement-Learned Semantic Perturbation for Backdoor Defense in VLMs <br> <sup><sub>*Shuhan Xu, Siyuan Liang, Hongling Zheng, Aishan Liu, Xinbiao Wang, Yong Luo, et al.*</sub></sup> | 用 RL 学到的语义扰动，在不知道触发器的情况下消除 VLM 中的后门行为 | [论文](https://arxiv.org/abs/2506.04743)\|[代码](https://github.com/Ciconey/SRD) |
| ICML<sup>†</sup><br><sup>2026</sup> | TCAP: Tri-Component Attention Profiling for Unsupervised Backdoor Detection in MLLM Fine-Tuning <br> <sup><sub>*Mingzu Liu, Hao Fang, Runmin Cong*</sub></sup> | 通过三成分注意力画像，无监督地过滤后门样本 | [论文](https://arxiv.org/abs/2601.21692)\|[代码](https://github.com/m1ng2u/TCAP) |
| arXiv<br><sup>2026</sup> | A Patch-based Cross-view Regularized Framework for Backdoor Defense in Multimodal Large Language Models <br> <sup><sub>*Tianmeng Fang, Yong Wang, Zetai Kong, Zengzhen Su, Jun Wang, Chengjin Yu, et al.*</sub></sup> | 用图像块增强和跨视角正则化约束 MLLM 中的后门行为 | [论文](https://arxiv.org/abs/2604.04488) |
| arXiv<br><sup>2026</sup> | Detecting Chain-of-Thought Hijacking in Backdoored Multimodal Large Reasoning Models `InertiaGuard` <br> <sup><sub>*Zhifang Zhang, Qi Wei, Weitong Chen, Olaf Maennel, Wei Emma Zhang, zuomin ren, et al.*</sub></sup> | 免训练的 CoT 劫持检测器：诚实推理会在高熵时刻修正，劫持则几乎确定性地转向 | [论文](https://arxiv.org/abs/2610.16598) |
| arXiv<br><sup>2026</sup> | Not All Tokens Are Equal: Region-Aware Consistency Repair of Backdoors in MLLMs `RACER` <br> <sup><sub>*Jiali Wei, Ming Fan, Mingkun Zhang, Haoyu Wang, Jun Sun, Guoheng Sun, et al.*</sub></sup> | 利用逐层 token 演化的区域感知一致性进行模型级修复 | [论文](https://arxiv.org/abs/2608.24354) |
| arXiv<br><sup>2026</sup> | Selective Channel Restoration for Backdoored Vision-Language Models `PSR` <br> <sup><sub>*Shuming Liu, Zhifang Zhang, Suqin Yuan, Khin Mi Mi Aung, Zhuoyi Lin, Lei Feng*</sub></sup> | Perturb-Select-Restore：对投影层做稀疏更新，利用被植入后门的 VLM 的「投影脆弱性」 | [论文](https://arxiv.org/abs/2609.37759) |
| arXiv<br><sup>2026</sup> | Self-Purification Mitigates Backdoors in Multimodal Diffusion Language Models `DiSP` <br> <sup><sub>*Guangnian Wan, Qi Li, Gongfan Fang, Xinyin Ma, Xinchao Wang*</sub></sup> | 面向多模态扩散语言模型后门的自净化防御 | [论文](https://arxiv.org/abs/2602.22246) |
| arXiv<br><sup>2026</sup> | Test-Time Attention Purification for Backdoored Large Vision Language Models `CleanSight` <br> <sup><sub>*Zhifang Zhang, Bojun Yang, Shuo He, Weitong Chen, Wei Emma Zhang, Olaf Maennel, et al.*</sub></sup> | 面向被植入后门的 LVLM 的免训练、测试时注意力净化 | [论文](https://arxiv.org/abs/2603.12989) |
| NeurIPS<sup>‡</sup><br><sup>2025</sup> | Backdoor Cleaning without External Guidance in MLLM Fine-tuning `BYE` <br> <sup><sub>*Xuankun Rong, Wenke Huang, Jian Liang, Jinhe Bi, Xun Xiao, Yiming Li, et al.*</sub></sup> | 在 MLLM 微调过程中利用注意力熵模式过滤后门样本，无需外部指导 | [论文](https://arxiv.org/abs/2505.16916)\|[代码](https://github.com/XuankunRong/BYE) |
| arXiv<br><sup>2025</sup> | Robust Anti-Backdoor Instruction Tuning in LVLMs <br> <sup><sub>*Yuan Xun, Siyuan Liang, Xiaojun Jia, Xinwei Liu, Xiaochun Cao*</sub></sup> | 只微调适配器和文本嵌入的鲁棒指令微调，用于抵御后门 | [论文](https://arxiv.org/abs/2506.05401) |

</details>

<details>
<summary><h3 id="bd-clip">🧲 视觉-语言预训练（CLIP 与 SSL 编码器）</h3></summary>

<h4>攻击 (19)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| IEEE TCSVT<br><sup>2026</sup> | BadPromptFL: Parameters-Free Backdoor Attack on Vision-Language Federated Learning <br> <sup><sub>*Maozhen Zhang, Mengnan Zhao, Wei Wang, Bo Wang*</sub></sup> | 针对视觉-语言模型基于提示的联邦学习的后门攻击，不触碰模型参数 | [论文](https://ieeexplore.ieee.org/document/11569791/)\|[arXiv](https://arxiv.org/abs/2508.08040) |
| AAAI<br><sup>2026</sup> | Dormant Backdoor: Weaponizing Model Finetuning for Feasible Backdoor Attacks Against Pretrained Models <br> <sup><sub>*Ruitao Li, Jiakai Wang, Hairong Chen, Huihu Ding, Jinghan Zhou, Renshuai Tao*</sub></sup> | 以过程为触发器：休眠后门被受害者自己的下游微调放大（在微调轨迹上做双层优化） | [论文](https://ojs.aaai.org/index.php/AAAI/article/view/39480)\|[代码](https://github.com/Blury233/FinetuningBackdoor/) |
| IEEE IoT-J<br><sup>2026</sup> | Stealthy Backdoor Carriers: The Threat of Visual Prompts to CLIP `SBC` <br> <sup><sub>*Maozhen Zhang, Mengnan Zhao, Wei Wang, Bo Wang*</sub></sup> | 隐蔽后门载体：视觉提示隐秘且持久地向 CLIP 注入后门 | [论文](https://ieeexplore.ieee.org/abstract/document/11328089)\|[代码](https://github.com/Maozhen-Zhang/sbc) |
| arXiv<br><sup>2026</sup> | Adjustable Text-Guided Backdoor Attacks with Natural-Word Triggers on Multimodal Pretrained Models `TGB` <br> <sup><sub>*Yiyang Zhang, Chaojian Yu, Ziming Hong, Yuanjie Shao, Qinmu Peng, Tongliang Liu, et al.*</sub></sup> | 自然词触发器，并可通过视觉对抗扰动调节攻击强度 | [论文](https://arxiv.org/abs/2604.05809)\|[代码](https://github.com/feng07zyy/TGB) |
| arXiv<br><sup>2026</sup> | Backdoor Attacks on Multi-modal Contrastive Learning <br> <sup><sub>*Simi D Kuniyilh, Rita Machacy*</sub></sup> | 多模态对比学习后门攻击综述 | [论文](https://arxiv.org/abs/2601.11006) |
| arXiv<br><sup>2026</sup> | BadCLIP++: Stealthy and Persistent Backdoors in Multimodal Contrastive Learning <br> <sup><sub>*Siyuan Liang, Yongcheng Jing, Yingjie Wang, Jiaxing Huang, Ee-chien Chang, Dacheng Tao*</sub></sup> | 语义融合的二维码微型触发器，在多模态对比学习中实现隐蔽且持久的后门 | [论文](https://arxiv.org/abs/2602.17168) |
| CVPR<br><sup>2025</sup> | Invisible Backdoor Attack against Self-supervised Learning <br> <sup><sub>*Hanrong Zhang, Zhenting Wang, Boheng Li, Fulin Lin, Tingxu Han, Mingyu Jin, et al.*</sub></sup> | 优化得到与 SSL 数据增强解耦的不可察觉触发器 | [论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Zhang_Invisible_Backdoor_Attack_against_Self-supervised_Learning_CVPR_2025_paper.pdf)\|[arXiv](https://arxiv.org/abs/2405.14672)\|[代码](https://github.com/Zhang-Henry/INACTIVE) |
| ICML<br><sup>2025</sup> | MP-Nav: Enhancing Data Poisoning Attacks against Multimodal Learning <br> <sup><sub>*Jingfeng Zhang, Prashanth Krishnamurthy, Naman Patel, Anthony Tzes, Farshad Khorrami*</sub></sup> | 挑选概念对和稳健样本，使多模态数据投毒效果大幅提升 | [论文](https://icml.cc/virtual/2025/poster/43444) |
| IEEE TMM<br><sup>2025</sup> | Rapid Switchable Backdoor Attack on Any CLIP Model With Multiple Target Classes `MRTNet` <br> <sup><sub>*Bing Wang, Kun Cao, Dizhan Xue, Shengsheng Qian, Changsheng Xu*</sub></sup> | 对任意 CLIP 模型发起多目标后门攻击，可快速切换目标，无需重新训练受害模型 | [论文](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11552011) |
| NeurIPS<sup>†</sup><br><sup>2025</sup> | ToxicTextCLIP: Text-Based Poisoning and Backdoor Attacks on CLIP Pre-training <br> <sup><sub>*Xin Yao, Haiyang Zhao, Yimin Chen, Jiawei Guo, Kecheng Huang, Ming Zhao*</sub></sup> | 生成高质量对抗文本，在预训练阶段从文本侧对 CLIP 投毒并植入后门 | [论文](https://arxiv.org/abs/2511.00446)\|[代码](https://github.com/xinyaocse/ToxicTextCLIP/) |
| arXiv<br><sup>2025</sup> | Backdooring CLIP through Concept Confusion `CCA` <br> <sup><sub>*Lijie Hu, Junchi Liao, Weimin Lyu, Shaopeng Fu, Tianhao Huang, Shu Yang, et al.*</sub></sup> | 概念混淆攻击：人类可理解的概念充当内部触发器，无需显式修改输入 | [论文](https://arxiv.org/abs/2503.09095) |
| MICCAI<br><sup>2024</sup> | BAPLe: Backdoor Attacks on Medical Foundational Models using Prompt Learning <br> <sup><sub>*Asif Hanif, Fahad Shamshad, Muhammad Awais, Muzammal Naseer, Fahad Shahbaz Khan, Karthik Nandakumar, et al.*</sub></sup> | 在提示学习过程中，通过可学习提示向医学基础模型植入后门 | [论文](https://papers.miccai.org/miccai-2024/094-Paper3117.html)\|[arXiv](https://arxiv.org/abs/2408.07440)\|[代码](https://github.com/asif-hanif/baple) |
| CVPR<br><sup>2024</sup> | BadCLIP: Dual-Embedding Guided Backdoor Attack on Multimodal Contrastive Learning <br> <sup><sub>*Siyuan Liang, Mingli Zhu, Aishan Liu, Baoyuan Wu, Xiaochun Cao, Ee-Chien Chang*</sub></sup> | 双嵌入引导的触发器优化，在多模态对比学习中实现隐蔽后门 | [论文](https://openaccess.thecvf.com/content/CVPR2024/html/Liang_BadCLIP_Dual-Embedding_Guided_Backdoor_Attack_on_Multimodal_Contrastive_Learning_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2311.12075)\|[代码](https://github.com/LiangSiyuan21/BadCLIP) |
| CVPR<br><sup>2024</sup> | BadCLIP: Trigger-Aware Prompt Learning for Backdoor Attacks on CLIP <br> <sup><sub>*Jiawang Bai, Kuofeng Gao, Shaobo Min, Shu-Tao Xia, Zhifeng Li, Wei Liu*</sub></sup> | 触发器感知的提示学习同时影响图像和文本编码器，为下游 CLIP 植入后门 | [论文](https://openaccess.thecvf.com/content/CVPR2024/html/Bai_BadCLIP_Trigger-Aware_Prompt_Learning_for_Backdoor_Attacks_on_CLIP_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2311.16194)\|[代码](https://github.com/jiawangbai/BadCLIP) |
| IEEE S&P<br><sup>2024</sup> | Distribution Preserving Backdoor Attack in Self-supervised Learning <br> <sup><sub>*Guanhong Tao, Zhenting Wang, Shiwei Feng, Guangyu Shen, Shiqing Ma, Xiangyu Zhang*</sub></sup> | 保持分布的投毒：把投毒样本拉回分布内，以规避 SSL 后门防御 | [论文](https://ieeexplore.ieee.org/abstract/document/10646825) |
| Comput. Secur.<br><sup>2024</sup> | GhostEncoder: Stealthy Backdoor Attacks with Dynamic Triggers to Pre-trained Encoders in Self-supervised Learning <br> <sup><sub>*Qiannan Wang, Changchun Yin, Zhe Liu, Liming Fang, Run Wang, Chenhao Lin*</sub></sup> | 用于自监督编码器后门的动态、不可见触发器 | [论文](https://www.sciencedirect.com/science/article/abs/pii/S0167404824001561)\|[arXiv](https://arxiv.org/abs/2310.00626) |
| ICML<br><sup>2023</sup> | Data Poisoning Attacks Against Multimodal Encoders <br> <sup><sub>*Ziqing Yang, Xinlei He, Zheng Li, Michael Backes, Mathias Humbert, Pascal Berrang, et al.*</sub></sup> | 针对多模态编码器（图像侧 / 文本侧）的三种投毒攻击，并给出训练前与训练后的防御 | [论文](https://proceedings.mlr.press/v202/yang23f.html)\|[arXiv](https://arxiv.org/abs/2209.15266)\|[代码](https://github.com/zqypku/mm_poison/) |
| IEEE S&P<br><sup>2022</sup> | BadEncoder: Backdoor Attacks to Pre-trained Encoders in Self-Supervised Learning <br> <sup><sub>*Jinyuan Jia, Yupei Liu, Neil Zhenqiang Gong*</sub></sup> | 首个针对自监督编码器的后门：优化出带后门的图像编码器，使所有下游分类器都继承该后门 | [论文](https://ieeexplore.ieee.org/document/9833644)\|[arXiv](https://arxiv.org/abs/2108.00352)\|[代码](https://github.com/jinyuan-jia/BadEncoder) |
| arXiv<br><sup>2021</sup> | Poisoning and Backdooring Contrastive Learning <br> <sup><sub>*Nicholas Carlini, Andreas Terzis*</sub></sup> | 只需投毒极小比例的网络级图文对，就能在对比式（CLIP 类）预训练中植入后门 | [论文](https://arxiv.org/abs/2106.09667) |

<h4>防御 (28)</h4>

| **发表** | **标题** | **核心思路** | **链接** |
| :------: | :----------------------------------------------------------- | :----------------------------------------- | :------: |
| AAAI<br><sup>2026</sup> | DIFT: Protecting Contrastive Learning Against Data Poisoning Backdoor Attacks <br> <sup><sub>*Jiang Zhu, Yulin Jin, Qingqing Ye, Zhibiao Guo, Kun Fang, Ruochen Du, et al.*</sub></sup> | 训练期防御：在对比学习早期基于密度识别投毒样本，再通过微调清除后门 | [论文](https://ojs.aaai.org/index.php/AAAI/article/view/37141) |
| NDSS<br><sup>2026</sup> | InverTune: A Backdoor Defense Method for Multimodal Contrastive Learning via Backdoor-Adversarial Correlation Analysis <br> <sup><sub>*Mengyuan Sun, Yu Li, Yuchen Liu, Bo Du, Yunjie Ge*</sub></sup> | 通过触发器反演和微调清除多模态对比模型中的后门，假设条件极少 | [论文](https://www.ndss-symposium.org/wp-content/uploads/2026-f1666-paper.pdf)\|[arXiv](https://arxiv.org/abs/2506.12411) |
| PAKDD<br><sup>2026</sup> | Region-Level Black-Box Defense Against Stealthy Embedding-Space Backdoors in CLIP `CLIPGuard` <br> <sup><sub>*Ahmed Abdelnaby, Mohamed Elmahallawy*</sub></sup> | 针对 CLIP 嵌入空间后门的轻量级黑盒区域级防御 | [论文](https://link.springer.com/chapter/10.1007/978-981-92-1947-6_20)\|[arXiv](https://arxiv.org/abs/2609.31558)\|[代码](https://github.com/wsu-cyber-security-lab-ai/CLIPGuard) |
| MTAP<br><sup>2026</sup> | Robust Defense Strategies for Multimodal Contrastive Learning: Efficient Fine-tuning Against Backdoor Attacks <br> <sup><sub>*Md. Iqbal Hossain, Afia Sajeeda, Neeresh Kumar Perla, Ming Shao*</sub></sup> | 将被投毒的 CLIP 与预言机模型对比，定位触发器和受影响的标签，从而修正模型 | [论文](https://link.springer.com/article/10.1007/s11042-026-21339-x)\|[arXiv](https://arxiv.org/abs/2511.13545) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | CLIP-Inspector: Model-Level Backdoor Detection for Prompt-Tuned CLIP via OOD Trigger Inversion <br> <sup><sub>*Akshit Jindal, Saket Anand, Chetan Arora, Vikram Goyal*</sub></sup> | 模型级检测提示微调后的 CLIP 是否被植入后门，并重建触发器 | [论文](https://arxiv.org/abs/2604.09101) |
| NeurIPS<sup>†</sup><br><sup>2026</sup> | DetectViT: Test-time Backdoor Detection for Vision Transformers via Inter-Head Attention Discrepancy <br> <sup><sub>*Siquan Huang, Yijiang Li, Xingfu Yan, Ningzhi Gao, Leyu Shi, Ying Gao*</sub></sup> | 根据注意力劫持模式在测试时检测 ViT 后门，无需数据或输出 | [论文](https://arxiv.org/abs/2611.23770)\|[代码](https://github.com/siquanhuang/DetectViT) |
| NeurIPS<br><sup>2026</sup> | The Platonic Defense: Backdoor Defense for Self-Supervised Encoders in the Era of Large Scale Pre-training <br> <sup><sub>*Tuo Chen, Minjing Dong, Benlei Cui, Jie Gui, Jian Liu*</sub></sup> | 基于“柏拉图表示”假设的自监督编码器黑盒测试时防御，与攻击、模型和模态无关 | [论文](https://openreview.net/forum?id=AprP1QZ0Te) |
| CVPR Findings<sup>†</sup><br><sup>2026</sup> | Perturb and Recover: Fine-tuning for Effective Backdoor Removal from CLIP `PAR` <br> <sup><sub>*Naman Deep Singh, Francesco Croce, Matthias Hein*</sub></sup> | Perturb and Recover：通过简单微调清除 CLIP 中的后门，同时保持准确率 | [论文](https://arxiv.org/abs/2412.00727)\|[代码](https://github.com/nmndeep/PerturbAndRecover) |
| arXiv<br><sup>2026</sup> | BAPLe++: Cross-Model Transferability and Prompt-Level Defense of Backdoors in Medical Foundation Models <br> <sup><sub>*Ufaq Khan, Umair Nawaz, Satyajit Tourani, Awais Rauf, Fahad Shamshad, Asif Hanif, et al.*</sub></sup> | 基于提示的后门的跨模型迁移，并提出提示级防御 DePLe | [论文](https://arxiv.org/abs/2611.10764)\|[代码](https://github.com/Ufaqkhan/Baple-Plus-Plus) |
| arXiv<br><sup>2026</sup> | BackdoorIDS: Zero-shot Backdoor Detection for Pretrained Vision Encoder <br> <sup><sub>*Siquan Huang, Yijiang Li, Ningzhi Gao, Xingfu Yan, Leyu Shi, Ying Gao*</sub></sup> | 面向预训练视觉编码器的零样本、推理期后门样本检测 | [论文](https://arxiv.org/abs/2603.11664) |
| arXiv<br><sup>2026</sup> | Beyond Native Success: Auditing Deployment-Interface Exposure of CLIP Backdoors `DIFE` <br> <sup><sub>*Kunlan Xiang, Haomiao Yang, Wenbo Jiang*</sub></sup> | 在不同部署接口上审计被植入后门的 CLIP 检查点 | [论文](https://arxiv.org/abs/2606.17815) |
| arXiv<br><sup>2026</sup> | GARD: Gradient-Guided Adversarial Representation Defense against Backdoors in Multimodal Contrastive Learning Models <br> <sup><sub>*Yuhong Wang, Yujun Cai, Lei Feng, Songze Li*</sub></sup> | 由梯度引导、与目标和触发器无关的事后防御 | [论文](https://arxiv.org/abs/2611.14143) |
| arXiv<br><sup>2026</sup> | When Modalities Fail to Tango: Conformal Backdoor Detection in Multimodal Contrastive Learning <br> <sup><sub>*Yiming Chen, Kemou Li, Haiwei Wu, Jiantao Zhou*</sub></sup> | 用共形预测为检测投毒图文对提供可证明的置信界 | [论文](https://arxiv.org/abs/2608.04052) |
| ICML<br><sup>2025</sup> | A Closer Look at Backdoor Attacks on CLIP <br> <sup><sub>*Shuo He, Zhifang Zhang, Feng Liu, Roy Lee, Bo An, Lei Feng*</sub></sup> | 实证研究 CLIP 内部如何表示后门图像 | [论文](https://icml.cc/virtual/2025/poster/46006) |
| CVPR<br><sup>2025</sup> | DeDe: Detecting Backdoor Samples for SSL Encoders via Decoders <br> <sup><sub>*Sizai Hou, Songze Li, Duanyi Yao*</sub></sup> | 通过解码发现被激活的后门映射，在 SSL 编码器上检测带触发器的输入 | [论文](https://openaccess.thecvf.com/content/CVPR2025/html/Hou_DeDe_Detecting_Backdoor_Samples_for_SSL_Encoders_via_Decoders_CVPR_2025_paper.html)\|[arXiv](https://arxiv.org/abs/2411.16154)\|[代码](https://github.com/tardisblue9/DeDe) |
| ICLR<br><sup>2025</sup> | Detecting Backdoor Samples in Contrastive Language Image Pretraining <br> <sup><sub>*Hanxun Huang, Sarah Erfani, Yige Li, Xingjun Ma, James Bailey*</sub></sup> | 检测网络级 CLIP 数据中的后门样本（例如约 15 分钟清洗完 CC3M） | [论文](https://iclr.cc/virtual/2025/poster/30032)\|[arXiv](https://arxiv.org/abs/2502.01385)\|[代码](https://github.com/HanxunH/Detect-CLIP-Backdoor-Samples) |
| TMLR<sup>†</sup><br><sup>2025</sup> | Effective Backdoor Mitigation in Vision-Language Models Depends on the Pre-training Objective <br> <sup><sub>*Sahil Verma, Gantavya Bhatt, Avi Schwarzschild, Soumye Singhal, Arnav Mohanty Das, Chirag Shah, et al.*</sub></sup> | 表明 CleanCLIP 的效果在很大程度上取决于预训练目标 | [论文](https://arxiv.org/abs/2311.14948) |
| arXiv<br><sup>2025</sup> | Assimilation Matters: Model-level Backdoor Detection in Vision-Language Pretrained Models `AMDET` <br> <sup><sub>*Zhongqi Wang, Jie Zhang, Shiguang Shan, Xilin Chen*</sub></sup> | 无需先验知识的 CLIP 模型级后门检测；在 OpenAI CLIP 中发现了天然的后门特征 | [论文](https://arxiv.org/abs/2512.00343)\|[代码](https://github.com/Robin-WZQ/AMDET) |
| arXiv<br><sup>2025</sup> | Neural Antidote: Class-Wise Prompt Tuning for Purifying Backdoors in CLIP `CBPT` <br> <sup><sub>*Jiawei Kong, Hao Fang, Sihang Guo, Chenxi Qing, Kuofeng Gao, Bin Chen, et al.*</sub></sup> | 按类别进行后门提示微调，仅通过文本提示净化被投毒的 CLIP | [论文](https://arxiv.org/abs/2502.19269) |
| CVPR<br><sup>2024</sup> | Semantic Shield: Defending Vision-Language Models Against Backdooring and Poisoning via Fine-grained Knowledge Alignment <br> <sup><sub>*Alvi Md Ishmam, Christopher Thomas*</sub></sup> | 为对比训练的 VLM 抵御后门和投毒攻击 | [论文](https://openaccess.thecvf.com/content/CVPR2024/html/Ishmam_Semantic_Shield_Defending_Vision-Language_Models_Against_Backdooring_and_Poisoning_via_CVPR_2024_paper.html)\|[arXiv](https://arxiv.org/abs/2411.15673)\|[代码](https://github.com/IshmamAlvi/Semantic-Shield) |
| ICML<sup>‡</sup><br><sup>2024</sup> | Better Safe than Sorry: Pre-training CLIP against Targeted Data Poisoning and Backdoor Attacks `SafeCLIP` <br> <sup><sub>*Wenhan Yang, Jingdong Gao, Baharan Mirzasoleiman*</sub></sup> | 安全地预训练 CLIP，抵御定向数据投毒和后门攻击 | [论文](https://arxiv.org/abs/2310.05862)\|[代码](https://github.com/BigML-CS-UCLA/SafeCLIP) |
| arXiv<br><sup>2024</sup> | Adversarial Backdoor Defense in CLIP `ABD` <br> <sup><sub>*Junhao Kuang, Siyuan Liang, Jiawei Liang, Kuanrong Liu, Xiaochun Cao*</sub></sup> | 对抗式后门防御：用数据增强让特征与精心构造的对抗样本对齐 | [论文](https://arxiv.org/abs/2409.15968) |
| arXiv<br><sup>2024</sup> | CleanerCLIP: Fine-grained Counterfactual Semantic Augmentation for Backdoor Defense in Contrastive Learning <br> <sup><sub>*Yuan Xun, Siyuan Liang, Xiaojun Jia, Xinwei Liu, Xiaochun Cao*</sub></sup> | 细粒度反事实语义增强，强化 CLIP 的后门清除 | [论文](https://arxiv.org/abs/2409.17601) |
| arXiv<br><sup>2024</sup> | Defending Multimodal Backdoored Models by Repulsive Visual Prompt Tuning `RVPT` <br> <sup><sub>*Zhifang Zhang, Shuo He, Haobo Wang, Bingquan Shen, Lei Feng*</sub></sup> | 带特征排斥损失的排斥式视觉提示微调，为被植入后门的 CLIP 提供防御 | [论文](https://arxiv.org/abs/2412.20392) |
| USENIX Security<br><sup>2023</sup> | ASSET: Robust Backdoor Data Detection Across a Multiplicity of Deep Learning Paradigms <br> <sup><sub>*Minzhou Pan, Yi Zeng, Lingjuan Lyu, Xue Lin, Ruoxi Jia*</sub></sup> | 主动在后门样本与干净样本上诱导出不同行为，从而在多种学习范式下检测投毒数据 | [论文](https://www.usenix.org/conference/usenixsecurity23/presentation/pan)\|[arXiv](https://arxiv.org/abs/2302.11408)\|[代码](https://github.com/ruoxi-jia-group/ASSET) |
| ICCV<br><sup>2023</sup> | CleanCLIP: Mitigating Data Poisoning Attacks in Multimodal Contrastive Learning <br> <sup><sub>*Hritik Bansal, Nishad Singhi, Yu Yang, Fan Yin, Aditya Grover, Kai-Wei Chang*</sub></sup> | 用单模态自监督目标微调，打破 CLIP 中触发器与目标之间的虚假关联 | [论文](https://openaccess.thecvf.com/content/ICCV2023/html/Bansal_CleanCLIP_Mitigating_Data_Poisoning_Attacks_in_Multimodal_Contrastive_Learning_ICCV_2023_paper.html)\|[arXiv](https://arxiv.org/abs/2303.03323)\|[代码](https://github.com/nishadsinghi/CleanCLIP) |
| CVPR<br><sup>2023</sup> | Detecting Backdoors in Pre-trained Encoders `DECREE` <br> <sup><sub>*Shiwei Feng, Guanhong Tao, Siyuan Cheng, Guangyu Shen, Xiangzhe Xu, Yingqi Liu, et al.*</sub></sup> | 首个面向预训练编码器的后门检测方法，既不需要分类头也不需要标签 | [论文](https://openaccess.thecvf.com/content/CVPR2023/html/Feng_Detecting_Backdoors_in_Pre-Trained_Encoders_CVPR_2023_paper.html)\|[arXiv](https://arxiv.org/abs/2303.15180)\|[代码](https://github.com/GiantSeaweed/DECREE) |
| NeurIPS<br><sup>2023</sup> | Robust Contrastive Language-Image Pre-training against Data Poisoning and Backdoor Attacks `RoCLIP` <br> <sup><sub>*Wenhan Yang, Jingdong Gao, Baharan Mirzasoleiman*</sub></sup> | 鲁棒的 CLIP 预训练，抵御定向投毒和后门 | [论文](https://proceedings.neurips.cc/paper_files/paper/2023/hash/2232e8fee69b150005ac420bfa83d705-Abstract-Conference.html)\|[arXiv](https://arxiv.org/abs/2303.06854) |

</details>


--------------------------------------------------------------------------------------


<details open>
<summary><h2 id="benchmarks">📊 基准与数据集</h2></summary>

**🧠 思维导图** · 按子方向列出代表性工作（完整列表见下方表格）

```mermaid
mindmap
  root((基准与数据集))
    Web
      MiniWoB++ · WebShop
      Mind2Web · Mind2Web 2
      WebArena · VisualWebArena
      WebVoyager · Online-Mind2Web
      WebArena-Pro · TimeWarp
      ShopGym · Persona2Web
    移动端
      AITW · AndroidControl
      AndroidWorld · AndroidLab
      SPA-Bench · A3
      GUI Odyssey · AMEX
      iOSWorld · AndroidDaily
      MemGUI-Bench · GUI-CEval
    桌面与操作系统
      OSWorld · OSWorld 2.0
      WindowsAgentArena · WindowsWorld
      macOSWorld · MacAgentBench
      TheAgentCompany · SaaS-Bench
      Spider2-V · ScienceBoard
      OSWorld-Science · CADWorld
    跨平台
      VisualAgentBench · CRAB
      AgentStudio · GUI-World
      OS-Omni · GUITAR
      ComponentBench · CUA-Recovery
    定位与理解
      ScreenSpot-Pro · UI-Vision
      MMBench-GUI · AutoGUI-v2
      ScreenHaystack · IGG
      GUI-Primitives · WinDeskGround
      Screen2Words · Widget Captioning
```

<h4 id="bench-web">- Web</h4>

| **名称** | **发表** | **标题** | **链接** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[WebArena-Pro](https://github.com/McGill-NLP/webarena-pro)** | NeurIPS<br><sup>2026</sup> | WebArena-Pro: A Heterogeneous, Multimodal, Reproducible Benchmark for Web Agents <br> <sup><sub>*Imene Kerboua, Fatemeh Pesaran Zadeh, Xing Han Lù, Weijian Qi, Alexander Miller, Junyi Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2611.17955)\|[代码](https://github.com/McGill-NLP/webarena-pro) |
| **ShopGym** | NeurIPS<br><sup>2026</sup> | ShopGym: An Integrated Framework for Realistic Simulation and Scalable Benchmarking of E-Commerce Web Agents <br> <sup><sub>*Chinmay Savadikar, Mingyu Zhao, Yuanzheng Zhu, Han Li, Shuang Xie, Alberto Castelo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.16116)\|代码 |
| **[TimeWarp](https://github.com/sparklabutah/timewarp)** | NeurIPS<br><sup>2026</sup> | TimeWarp: Evaluating Web Agents by Revisiting the Past <br> <sup><sub>*Md Farhan Ishmam, Kenneth Marino*</sub></sup> | [论文](https://arxiv.org/abs/2603.04949)\|[代码](https://github.com/sparklabutah/timewarp) |
| **BreakingWeb** | NeurIPS<br><sup>2026</sup> | Constructing Challenging Browser-Use Tasks by Controlled Environment Interventions <br> <sup><sub>*Xunjian Yin, Tianchen Guan, Jinao Wang, Weili Cao, Daisy Lin, Royce Cheng-Yue, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.35814)\|[项目主页](https://breakingweb.app) |
| **Ledger** | NeurIPS<br><sup>2026</sup> | Ledger: A Path-Validated, Database-Grounded Benchmark for Enterprise Web Agents <br> <sup><sub>*Xiao Yang, Mo Sha, Yiran Li, Chengjin Tian, Sheng Wang, Fangyuan Zhou, et al.*</sub></sup> | [论文](https://openreview.net/forum?id=LUGEM2rYcv)\|代码 |
| **Persona2Web** | ICML<br><sup>2026</sup> | Persona2Web: Benchmarking Personalized Web Agents for Contextual Reasoning with User History <br> <sup><sub>*Serin Kim, Sangam Lee, Dongha Lee*</sub></sup> | [论文](https://arxiv.org/abs/2602.17003)\|[项目主页](https://serin-kimm.github.io/Persona2Web/) |
| **[Ego2Web](https://github.com/Yui010206/Ego2Web)** | CVPR<br><sup>2026</sup> | Ego2Web: A Web Agent Benchmark Grounded in Egocentric Videos <br> <sup><sub>*Shoubin Yu, Lei Shu, Antoine Yang, Yao Fu, Srinivas Sunkara, Maria Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.22529)\|[代码](https://github.com/Yui010206/Ego2Web) |
| **WebRetriever** | ECCV<br><sup>2026</sup> | WebRetriever: A Large-Scale Comprehensive Benchmark for Efficient Web Agent Evaluation <br> <sup><sub>*Wei Dong, Tianyu Fu, Zhe Yu, Hanning Wang, Anyang Su, Zhizhou Fang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2607.06118)\|[项目主页](https://mininglamp-ai.github.io/WebRetriever) |
| **Amazon-Bench** | ACL<br><sup>2026</sup> | A Functionality-Grounded Benchmark for Evaluating Web Agents in E-commerce Domains <br> <sup><sub>*Xianren Zhang, Shreyas Prasad, Di Wang, Qiuhai Zeng, Suhang Wang, Wenbo Yan, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.68/)\|代码 |
| **MirrorCAPTCHA** | ACL<br><sup>2026</sup> | MirrorCAPTCHA: Wild CAPTCHA, Wild Distribution, Wild Web-based Platform Meet Multimodal LLM Agents <br> <sup><sub>*Xiangyu Wu, Yuwei Hu, Tianyu Cui, Yueying Tian, Qing-Guo Chen, Zhao Xu, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.1431/)\|代码 |
| **SkillShift-Bench** | EMNLP<br><sup>2026</sup> | SkillShift-Bench: Benchmarking Skill Learning under Environment Evolution for Web Agents <br> <sup><sub>*Bo-Yu Chen, Zhi Zhou, Yu-Feng Li*</sub></sup> | [论文](https://arxiv.org/abs/2610.33528)\|[项目主页](https://skillshift-bench.github.io/) |
| **MisVisAgentBench** | EMNLP<br><sup>2026</sup> | When Charts Deceive Web Agents: A Paired Benchmark for Misleading Visualization-Grounded Tasks <br> <sup><sub>*Yisheng Li, Dongming Han, Hongkun Pan, Bingcheng Mao, Zijian Wang, Yunlong Mao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.12823)\|代码 |
| **CAP** | COLM<br><sup>2026</sup> | CAP: A Scalable Benchmark for Evaluating Cross-Site Browser Agents with Complex Actions and Perception <br> <sup><sub>*Zejun Xu, Taiyi Chen, Jin Li, Yongtong Gu, Qi Cheng, Aixuan Lv, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2608.08392)\|[项目主页](https://warriorxu0302.github.io/CAP-Bench/) |
| **WebStep** | COLM<br><sup>2026</sup> | Where Did It Go Wrong? Process-Level Evaluation of Web Agents with Semantic State Tracking <br> <sup><sub>*Jiwan Chung, JiHyuk Byun, Vibhav Vineet, Seon Joo Kim*</sub></sup> | [论文](https://arxiv.org/abs/2606.15673)\|[项目主页](https://jiwanchung.github.io/webstep) |
| **WebMall** | SIGIR<br><sup>2026</sup> | WebMall -- A Multi-Shop Benchmark for Evaluating Web Agents <br> <sup><sub>*Ralph Peeters, Aaron Steiner, Luca Schwarz, Julian Yuya Caspary, Christian Bizer*</sub></sup> | [论文](https://arxiv.org/abs/2508.13024)\|代码 |
| **VAF** | ACL Findings<br><sup>2026</sup> | How do Visual Attributes Influence Web Agents? A Comprehensive Evaluation of User Interface Design Factors <br> <sup><sub>*Kuai Yu, Naicheng Yu, Han Wang, Rui Yang, Huan Zhang*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.1723/)\|代码 |
| **KNOWS** | EMNLP Findings<br><sup>2026</sup> | The Hard Part Comes After Search: Benchmarking Web Agents on Synthesizing, Organizing, and Displaying Knowledge <br> <sup><sub>*Alexander Gill, Md Farhan Ishmam, Xuyen Nguyen, Neha Bhat, Parker Henry DeYoung, Fateme Hashemi Chaleshtori, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.2127/)\|代码 |
| **Odysseys** | arXiv<br><sup>2026</sup> | Odysseys: Benchmarking Web Agents on Realistic Long Horizon Tasks <br> <sup><sub>*Lawrence Keunho Jang, Jing Yu Koh, Daniel Fried, Ruslan Salakhutdinov*</sub></sup> | [论文](https://arxiv.org/abs/2604.24964)\|代码 |
| **[WebForge](https://github.com/yuandaxia2001/WebForge)** | arXiv<br><sup>2026</sup> | WebForge: Breaking the Realism-Reproducibility-Scalability Trilemma in Browser Agent Benchmark <br> <sup><sub>*Peng Yuan, Yuyang Yin, Yuxuan Cai, Zheng Wei*</sub></sup> | [论文](https://arxiv.org/abs/2604.10988)\|[代码](https://github.com/yuandaxia2001/WebForge) |
| **[Mind2Web 2](https://github.com/OSU-NLP-Group/Mind2Web-2)** | NeurIPS<br><sup>2025</sup> | Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge <br> <sup><sub>*Boyu Gou, Zanming Huang, Yuting Ning, Yu Gu, Michael Lin, Weijian Qi, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.21506)\|[代码](https://github.com/OSU-NLP-Group/Mind2Web-2) |
| **[MMInA](https://github.com/shulin16/MMInA)** | ACL<br><sup>2025</sup> | MMInA: Benchmarking Multihop Multimodal Internet Agents <br> <sup><sub>*Shulin Tian, Ziniu Zhang, Liangyu Chen, Ziwei Liu*</sub></sup> | [论文](https://arxiv.org/abs/2404.09992)\|[代码](https://github.com/shulin16/MMInA) |
| **[Online-Mind2Web](https://github.com/OSU-NLP-Group/Online-Mind2Web)** | COLM<br><sup>2025</sup> | An Illusion of Progress? Assessing the Current State of Web Agents <br> <sup><sub>*Tianci Xue, Weijian Qi, Tianneng Shi, Chan Hee Song, Boyu Gou, Dawn Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2504.01382)\|[代码](https://github.com/OSU-NLP-Group/Online-Mind2Web) |
| **[BrowserGym](https://github.com/ServiceNow/BrowserGym)** | TMLR<br><sup>2025</sup> | The BrowserGym Ecosystem for Web Agent Research <br> <sup><sub>*Thibault Le Sellier De Chezelles, Maxime Gasse, Alexandre Drouin, Massimo Caccia, Léo Boisvert, Megh Thakkar, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.05467)\|[代码](https://github.com/ServiceNow/BrowserGym) |
| **[WebChoreArena](https://github.com/WebChoreArena/WebChoreArena)** | arXiv<br><sup>2025</sup> | WebChoreArena: Evaluating Web Browsing Agents on Realistic Tedious Web Tasks <br> <sup><sub>*Atsuyuki Miyai, Zaiying Zhao, Kazuki Egashira, Atsuki Sato, Tatsumi Sunada, Shota Onohara, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2506.01952)\|[代码](https://github.com/WebChoreArena/WebChoreArena) |
| **[WorkArena](https://github.com/ServiceNow/WorkArena)** | ICML<br><sup>2024</sup> | WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks? <br> <sup><sub>*Alexandre Drouin, Maxime Gasse, Massimo Caccia, Issam H. Laradji, Manuel Del Verme, Tom Marty, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2403.07718)\|[代码](https://github.com/ServiceNow/WorkArena) |
| **[WebLINX](https://github.com/McGill-NLP/weblinx)** | ICML<br><sup>2024</sup> | WebLINX: Real-World Website Navigation with Multi-Turn Dialogue <br> <sup><sub>*Xing Han Lù, Zdeněk Kasner, Siva Reddy*</sub></sup> | [论文](https://arxiv.org/abs/2402.05930)\|[代码](https://github.com/McGill-NLP/weblinx) |
| **[WebArena](https://github.com/web-arena-x/webarena)** | ICLR<br><sup>2024</sup> | WebArena: A Realistic Web Environment for Building Autonomous Agents <br> <sup><sub>*Shuyan Zhou, Frank F. Xu, Hao Zhu, Xuhui Zhou, Robert Lo, Abishek Sridhar, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2307.13854)\|[代码](https://github.com/web-arena-x/webarena) |
| **[WebVoyager](https://github.com/MinorJerry/WebVoyager)** | ACL<br><sup>2024</sup> | WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models <br> <sup><sub>*Hongliang He, Wenlin Yao, Kaixin Ma, Wenhao Yu, Yong Dai, Hongming Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2401.13919)\|[代码](https://github.com/MinorJerry/WebVoyager) |
| **[VisualWebArena](https://github.com/web-arena-x/visualwebarena)** | ACL<br><sup>2024</sup> | VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks <br> <sup><sub>*Jing Yu Koh, Robert Lo, Lawrence Jang, Vikram Duvvur, Ming Chong Lim, Po-Yu Huang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2401.13649)\|[代码](https://github.com/web-arena-x/visualwebarena) |
| **AssistantBench** | EMNLP<br><sup>2024</sup> | AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks? <br> <sup><sub>*Ori Yoran, Samuel Joseph Amouyal, Chaitanya Malaviya, Ben Bogin, Ofir Press, Jonathan Berant*</sub></sup> | [论文](https://arxiv.org/abs/2407.15711)\|代码 |
| **[WebCanvas](https://github.com/iMeanAI/WebCanvas)** | arXiv<br><sup>2024</sup> | WebCanvas: Benchmarking Web Agents in Online Environments <br> <sup><sub>*Yichen Pan, Dehan Kong, Sida Zhou, Cheng Cui, Yifei Leng, Bing Jiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.12373)\|[代码](https://github.com/iMeanAI/WebCanvas) |
| **[Mind2Web](https://github.com/OSU-NLP-Group/Mind2Web)** | NeurIPS<br><sup>2023</sup> | Mind2Web: Towards a Generalist Agent for the Web <br> <sup><sub>*Xiang Deng, Yu Gu, Boyuan Zheng, Shijie Chen, Samuel Stevens, Boshi Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2306.06070)\|[代码](https://github.com/OSU-NLP-Group/Mind2Web) |
| **[WebShop](https://github.com/princeton-nlp/WebShop)** | NeurIPS<br><sup>2022</sup> | WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents <br> <sup><sub>*Shunyu Yao, Howard Chen, John Yang, Karthik Narasimhan*</sub></sup> | [论文](https://arxiv.org/abs/2207.01206)\|[代码](https://github.com/princeton-nlp/WebShop) |
| **[MiniWoB++](https://github.com/Farama-Foundation/miniwob-plusplus)** | ICLR<br><sup>2018</sup> | Reinforcement Learning on Web Interfaces Using Workflow-Guided Exploration <br> <sup><sub>*Evan Zheran Liu, Kelvin Guu, Panupong Pasupat, Tianlin Shi, Percy Liang*</sub></sup> | [论文](https://arxiv.org/abs/1802.08802)\|[代码](https://github.com/Farama-Foundation/miniwob-plusplus) |


<h4 id="bench-mobile">- 移动端</h4>

| **名称** | **发表** | **标题** | **链接** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[FingerTip 20K](https://github.com/tsinghua-fib-lab/FingerTip-20K)** | ICLR<br><sup>2026</sup> | FingerTip 20K: A Benchmark for Proactive and Personalized Mobile LLM Agents <br> <sup><sub>*Qinglong Yang, Haoming Li, Haotian Zhao, Xiaokai Yan, Jingtao Ding, Fengli Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.21071)\|[代码](https://github.com/tsinghua-fib-lab/FingerTip-20K) |
| **GUI-CEval** | CVPR<br><sup>2026</sup> | GUI-CEval: A Hierarchical and Comprehensive Chinese Benchmark for Mobile GUI Agents <br> <sup><sub>*Yang Li, Yuchen Liu, Haoyu Lu, Zhiqiang Xia, Hongzhen Wang, Kaiyang Han, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.15039)\|代码 |
| **[A3](https://github.com/YuxiangChai/A3)** | ACL<br><sup>2026</sup> | A3: Android Agent Arena for Mobile GUI Agents with Essential-State Procedural Evaluation <br> <sup><sub>*Yuxiang Chai, Shunye Tang, Han Xiao, Weifeng Lin, Hanhao Li, Jiayu Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2501.01149)\|[代码](https://github.com/YuxiangChai/A3) |
| **MobileWorld** | ACL<br><sup>2026</sup> | MobileWorld: Benchmarking Autonomous Mobile Agents in Agent-User Interactive and MCP-Augmented Environments <br> <sup><sub>*Quyu Kong, Xu Zhang, Zhenyu Yang, Nolan Gao, Chen Liu, Panrong Tong, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2512.19432)\|代码 |
| **MAS-Bench** | ACL<br><sup>2026</sup> | MAS-Bench: A Unified Benchmark for Shortcut-Augmented Hybrid Mobile GUI Agents <br> <sup><sub>*Pengxiang Zhao, Guangyi Liu, Yaozhen Liang, Weiqing He, Zhengxi Lu, WenHao Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2509.06477)\|代码 |
| **DAC-Bench** | ACL<br><sup>2026</sup> | DAC-Bench: A Decision-Aware Benchmark for Compositional Mobile GUI Tasks <br> <sup><sub>*Yuqing Zhang, Honghui Sheng, Xueyu Hu, Shengyu Zhang, Fei Wu*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.2064/)\|代码 |
| **[MobileGym](https://github.com/Purewhiter/mobilegym)** | EMNLP<br><sup>2026</sup> | MobileGym: A Verifiable and Highly Parallel Simulation Platform for Mobile GUI Agent Research <br> <sup><sub>*Dingbang Wu, Rui Hao, Haiyang Wang, Shuzhe Wu, Han Xiao, Zhenghong Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.26114)\|[代码](https://github.com/Purewhiter/mobilegym) |
| **MID-Bench** | EMNLP<br><sup>2026</sup> | Why Act Without Asking? Evaluating Mobile GUI Agents under Ambiguous Instructions <br> <sup><sub>*Yeongjae Cho, Jungwuk Park, Tae-Min Choi, Chiyoun Park, Mincheol Kim, Kookhoi Kim*</sub></sup> | [论文](https://aclanthology.org/2026.emnlp-main.1236/)\|代码 |
| **[AppSim-Bench](https://github.com/Acrab-Agentic-Labs/AppSim)** | EMNLP<br><sup>2026</sup> | APPSim-Bench: Bridging Real-world Apps and Reproducible Evaluation for Mobile GUI Agents <br> <sup><sub>*Jintian Feng, Long Chen, Xiao Yu, Jiayi Dai, Chenglong Liu, Haoru Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.07712)\|[代码](https://github.com/Acrab-Agentic-Labs/AppSim) |
| **D-GARA** | AAAI<br><sup>2026</sup> | D-GARA: A Dynamic Benchmarking Framework for GUI Agent Robustness in Real-World Anomalies <br> <sup><sub>*Sen Chen, Tong Zhao, Yi Bin, Fei Ma, Wenqi Shao, Zheng Wang*</sub></sup> | [论文](https://arxiv.org/abs/2511.16590)\|代码 |
| **ProBench** | AAAI<br><sup>2026</sup> | ProBench: Benchmarking GUI Agents with Accurate Process Information <br> <sup><sub>*Leyang Yang, Ziwei Wang, Xiaoxuan Tang, Sheng Zhou, Dajun Chen, Wei Jiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2511.09157)\|代码 |
| **[MemGUI-Bench](https://github.com/lgy0404/MemGUI-Bench)** | ACM MM<br><sup>2026</sup> | MemGUI-Bench: Benchmarking Memory of Mobile GUI Agents in Dynamic Environments <br> <sup><sub>*Guangyi Liu, Pengxiang Zhao, Yaozhen Liang, Qinyi Luo, Shunye Tang, Yuxiang Chai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2602.06075)\|[代码](https://github.com/lgy0404/MemGUI-Bench) |
| **AnyAppBench** | EMNLP Findings<br><sup>2026</sup> | Same Tasks, Different Apps: Why Mobile GUI Agents Fail to Generalize? <br> <sup><sub>*Tien Tran, Nam Ho Koh, Daiki E. Matsunaga, Ayush Jain, Kee-Eung Kim*</sub></sup> | [论文](https://arxiv.org/abs/2609.34139)\|[项目主页](https://anyappbench.github.io) |
| **AndroidReality** | arXiv<br><sup>2026</sup> | AndroidReality: How Far Are Mobile Agents from the Real World? <br> <sup><sub>*Xiaoou Liu, Longchao Da, Hanyang Chen, Yuan Ling, Hua Wei*</sub></sup> | [论文](https://arxiv.org/abs/2608.07775)\|代码 |
| **iOSWorld** | arXiv<br><sup>2026</sup> | iOSWorld: A Benchmark for Personally Intelligent Phone Agents <br> <sup><sub>*Lawrence Keunho Jang, Mareks Woodside, Geronimo Carom, Andrew Keunwoo Jang, Jing Yu Koh, Ruslan Salakhutdinov*</sub></sup> | [论文](https://arxiv.org/abs/2606.09764)\|代码 |
| **AndroidDaily** | arXiv<br><sup>2026</sup> | AndroidDaily: A Verifiable Benchmark for Mobile GUI Agents on Real-World Closed-Source Applications <br> <sup><sub>*Yifan Sui, Xin Huang, Hongbing Li, Fang Xu, Jiahe Lv, Haolong Yan, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.27761)\|代码 |
| **[KnowU-Bench](https://github.com/ZJU-REAL/KnowU-Bench)** | arXiv<br><sup>2026</sup> | KnowU-Bench: Towards Interactive, Proactive, and Personalized Mobile Agent Evaluation <br> <sup><sub>*Tongbo Chen, Zhengxi Lu, Zhan Xu, Guocheng Shao, Shaohan Zhao, Fei Tang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.08455)\|[代码](https://github.com/ZJU-REAL/KnowU-Bench) |
| **[VenusBench-Mobile](https://github.com/inclusionAI/UI-Venus/tree/VenusBench-Mobile)** | arXiv<br><sup>2026</sup> | VenusBench-Mobile: A Challenging and User-Centric Benchmark for Mobile GUI Agents with Capability Diagnostics <br> <sup><sub>*Yichen Gong, Zhuohan Cai, Sunhao Dai, Yuqi Zhou, Zhangxuan Gu, Changhua Meng, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.06182)\|[代码](https://github.com/inclusionAI/UI-Venus/tree/VenusBench-Mobile) |
| **MobileBench-OL** | arXiv<br><sup>2026</sup> | MobileBench-OL: A Comprehensive Chinese Benchmark for Evaluating Mobile GUI Agents in Real-World Environment <br> <sup><sub>*Qinzhuo Wu, Zhizhuo Yang, Hanhao Li, Pengzhi Gao, Wei Liu, Jian Luan*</sub></sup> | [论文](https://arxiv.org/abs/2601.20335)\|代码 |
| **[SPA-Bench](https://github.com/ai-agents-2030/SPA-Bench)** | ICLR<br><sup>2025</sup> | SPA-Bench: A Comprehensive Benchmark for SmartPhone Agent Evaluation <br> <sup><sub>*Jingxuan Chen, Derek Yuen, Bin Xie, Yuhao Yang, Gongwei Chen, Zhihao Wu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.15164)\|[代码](https://github.com/ai-agents-2030/SPA-Bench) |
| **[AndroidWorld](https://github.com/google-research/android_world)** | ICLR<br><sup>2025</sup> | AndroidWorld: A Dynamic Benchmarking Environment for Autonomous Agents <br> <sup><sub>*Christopher Rawles, Sarah Clinckemaillie, Yifan Chang, Jonathan Waltz, Gabrielle Lau, Marybeth Fair, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2405.14573)\|[代码](https://github.com/google-research/android_world) |
| **[GUI Odyssey](https://github.com/OpenGVLab/GUI-Odyssey)** | ICCV<br><sup>2025</sup> | GUIOdyssey: A Comprehensive Dataset for Cross-App GUI Navigation on Mobile Devices <br> <sup><sub>*Quanfeng Lu, Wenqi Shao, Zitao Liu, Lingxiao Du, Fanqing Meng, Boxuan Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.08451)\|[代码](https://github.com/OpenGVLab/GUI-Odyssey) |
| **[AndroidLab](https://github.com/THUDM/Android-Lab)** | ACL<br><sup>2025</sup> | AndroidLab: Training and Systematic Benchmarking of Android Autonomous Agents <br> <sup><sub>*Yifan Xu, Xiao Liu, Xueqiao Sun, Siyi Cheng, Hao Yu, Hanyu Lai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2410.24024)\|[代码](https://github.com/THUDM/Android-Lab) |
| **AMEX** | ACL Findings<br><sup>2025</sup> | AMEX: Android Multi-annotation Expo Dataset for Mobile GUI Agents <br> <sup><sub>*Yuxiang Chai, Siyuan Huang, Yazhe Niu, Han Xiao, Liang Liu, Dingyu Zhang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2407.17490)\|代码 |
| **[AndroidControl](https://github.com/google-research/google-research/tree/master/android_control)** | NeurIPS<br><sup>2024</sup> | On the Effects of Data Scale on UI Control Agents <br> <sup><sub>*Wei Li, William Bishop, Alice Li, Chris Rawles, Folawiyo Campbell-Ajala, Divya Tyamagundlu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.03679)\|[代码](https://github.com/google-research/google-research/tree/master/android_control) |
| **[AITZ](https://github.com/IMNearth/CoAT)** | EMNLP Findings<br><sup>2024</sup> | Android in the Zoo: Chain-of-Action-Thought for GUI Agents <br> <sup><sub>*Jiwen Zhang, Jihao Wu, Yihua Teng, Minghui Liao, Nuo Xu, Xiao Xiao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2403.02713)\|[代码](https://github.com/IMNearth/CoAT) |
| **[AndroidArena](https://github.com/AndroidArenaAgent/AndroidArena)** | KDD<br><sup>2024</sup> | Understanding the Weakness of Large Language Model Agents within a Complex Android Environment <br> <sup><sub>*Mingzhe Xing, Rongkai Zhang, Hui Xue, Qi Chen, Fan Yang, Zhen Xiao*</sub></sup> | [论文](https://arxiv.org/abs/2402.06596)\|[代码](https://github.com/AndroidArenaAgent/AndroidArena) |
| **[LlamaTouch](https://github.com/LlamaTouch/LlamaTouch)** | UIST<br><sup>2024</sup> | LlamaTouch: A Faithful and Scalable Testbed for Mobile UI Task Automation <br> <sup><sub>*Li Zhang, Shihe Wang, Xianqing Jia, Zhihan Zheng, Yunhe Yan, Longxi Gao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2404.16054)\|[代码](https://github.com/LlamaTouch/LlamaTouch) |
| **MobileAgentBench** | arXiv<br><sup>2024</sup> | MobileAgentBench: An Efficient and User-Friendly Benchmark for Mobile LLM Agents <br> <sup><sub>*Luyuan Wang, Yongyu Deng, Yiwei Zha, Guodong Mao, Qinmin Wang, Tianchen Min, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.08184)\|[项目主页](https://MobileAgentBench.github.io) |
| **[B-MoCA](https://github.com/jylee425/b-moca)** | arXiv<br><sup>2024</sup> | Benchmarking Mobile Device Control Agents across Diverse Configurations <br> <sup><sub>*Juyong Lee, Taywon Min, Minyong An, Dongyoon Hahm, Haeone Lee, Changyeon Kim, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2404.16660)\|[代码](https://github.com/jylee425/b-moca) |
| **[AITW](https://github.com/google-research/google-research/tree/master/android_in_the_wild)** | NeurIPS<br><sup>2023</sup> | Android in the Wild: A Large-Scale Dataset for Android Device Control <br> <sup><sub>*Christopher Rawles, Alice Li, Daniel Rodriguez, Oriana Riva, Timothy Lillicrap*</sub></sup> | [论文](https://arxiv.org/abs/2307.10088)\|[代码](https://github.com/google-research/google-research/tree/master/android_in_the_wild) |
| **[Mobile-Env](https://github.com/X-LANCE/Mobile-Env)** | arXiv<br><sup>2023</sup> | Mobile-Env: Building Qualified Evaluation Benchmarks for LLM-GUI Interaction <br> <sup><sub>*Danyang Zhang, Zhennan Shen, Rui Xie, Situo Zhang, Tianbao Xie, Zihan Zhao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2305.08144)\|[代码](https://github.com/X-LANCE/Mobile-Env) |
| **[PixelHelp](https://github.com/google-research/google-research/tree/master/seq2act)** | ACL<br><sup>2020</sup> | Mapping Natural Language Instructions to Mobile UI Action Sequences <br> <sup><sub>*Yang Li, Jiacong He, Xin Zhou, Yuan Zhang, Jason Baldridge*</sub></sup> | [论文](https://arxiv.org/abs/2005.03776)\|[代码](https://github.com/google-research/google-research/tree/master/seq2act) |


<h4 id="bench-desktop">- 桌面 / 操作系统</h4>

| **名称** | **发表** | **标题** | **链接** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **PPT-Eval** | ICML<br><sup>2026</sup> | PPT-Eval: A Benchmark for Computer-Use Agents on PowerPoint Tasks <br> <sup><sub>*Apurva Gandhi, Vishwas Suryanarayanan, Raja Hasnain Anwar, Firoz Shaik, Shubhang Desai, Thong Q. Nguyen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.31154)\|[项目主页](https://microsoft.github.io/ppteval) |
| **PSBench** | ICML<br><sup>2026</sup> | PSBench: Editing Image via GUI Agents in Photoshop <br> <sup><sub>*Yinuo Zhang, Zian Cheng, Ziya Zhao, Zongyu Li, Bingshuo Liu, Qingbin Liu, et al.*</sub></sup> | [论文](https://openreview.net/forum?id=O93cZGxYB1)\|代码 |
| **[ScienceBoard](https://github.com/OS-Copilot/ScienceBoard)** | ICLR<br><sup>2026</sup> | ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows <br> <sup><sub>*Qiushi Sun, Zhoumianze Liu, Chang Ma, Zichen Ding, Fangzhi Xu, Zhangyue Yin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2505.19897)\|[代码](https://github.com/OS-Copilot/ScienceBoard) |
| **DeskCraft** | EMNLP<br><sup>2026</sup> | DeskCraft: Benchmarking Desktop Agents on Professional Workflows and Human-in-the-Loop Collaboration <br> <sup><sub>*Wenkai Wang, Tao Xiong, Jingchen Ni, Yunpeng Bao, Xiyun Li, Tianqi Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.03103)\|代码 |
| **[GUI-360°](https://github.com/2020-qqtcg/GUI-360)** | EMNLP<br><sup>2026</sup> | GUI-360° : A Comprehensive Dataset and Benchmark for Desktop Productivity Computer-Using Agents <br> <sup><sub>*Jian Mu, Chaoyun Zhang, Chiming Ni, Lu Wang, Bo Qiao, Kartik Mathur, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2511.04307)\|[代码](https://github.com/2020-qqtcg/GUI-360) |
| **OLLA** | EMNLP<br><sup>2026</sup> | Are We There Yet? Assessing Computer-Use Agents for Blind Users’ Accessible Interaction with Desktop Applications <br> <sup><sub>*Satwik Ram Kodandaram, Monalika Padma Reddy, Xiaojun Bi, Jiawei Zhou, I. Ramakrishnan, Vikas Ashok*</sub></sup> | [论文](https://arxiv.org/abs/2609.00524)\|代码 |
| **OS-Marathon** | EMNLP<br><sup>2026</sup> | OS-Marathon: Benchmarking Computer-Use Agents on Vast-Horizon, Repetitive Tasks <br> <sup><sub>*Jing Wu, Wenjie Ai, Daphne Barretto, Yiye Chen, Qingyu Chen, Yuhang He, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.20650)\|代码 |
| **[MedCUA-Bench](https://github.com/Jia7878/MedCUA-BenchMark)** | EMNLP Findings<br><sup>2026</sup> | MedCUA-Bench: A Screenshot-Only Benchmark for Clinical Computer-Use Agents <br> <sup><sub>*Jia Yu, Zilong Wang, Xinyang Jiang, Dongsheng Li, Shuo Wang*</sub></sup> | [论文](https://arxiv.org/abs/2606.03203)\|[代码](https://github.com/Jia7878/MedCUA-BenchMark) |
| **[OSWorld-Science](https://github.com/DiscoAILab/OSWorld-Science)** | arXiv<br><sup>2026</sup> | OSWorld-Science: A Benchmark of Computer Use Agents for Learning and Using Scientific Software <br> <sup><sub>*Dingyuan Dai, Heli Qi, Lei Liu, Yinxi Li, Baiding Chen, Zijun Dou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.39903)\|[代码](https://github.com/DiscoAILab/OSWorld-Science) |
| **OSWorld-Pro** | arXiv<br><sup>2026</sup> | OSWorld-Pro: Process-based Evaluation for Computer Use Agents <br> <sup><sub>*Zhilin Wang, Shaokun Zhang, Yifan Zhang, Hao Zhang, Jin Xu, Binfeng Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.24890)\|代码 |
| **CADWorld** | arXiv<br><sup>2026</sup> | CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design <br> <sup><sub>*Zihan Dong, Yuanzhe Liu, Zhiyuan Ma, Qishi Zhan, Dehan Kong, Guohao Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.16251)\|[项目主页](https://cad-world.github.io) |
| **[OSWorld 2.0](https://github.com/xlang-ai/OSWorld-V2)** | arXiv<br><sup>2026</sup> | OSWorld 2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks <br> <sup><sub>*Mengqi Yuan, Zilong Zhou, Xinzhuang Xiong, Weiming Wu, Jiayang Sun, Jiamin Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.29537)\|[代码](https://github.com/xlang-ai/OSWorld-V2) |
| **[MacAgentBench](https://github.com/JetAstra/MacAgentBench)** | arXiv<br><sup>2026</sup> | MacAgentBench: Benchmarking AI Agents on Real-World macOS Desktop <br> <sup><sub>*Yikun Fu, Bowen Fu, Zhenyu Wu, Shuang Cheng, Xiaowei Sun, Bowen Yang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.22557)\|[代码](https://github.com/JetAstra/MacAgentBench) |
| **[WeaveBench](https://github.com/weavebench/WeaveBench)** | arXiv<br><sup>2026</sup> | WeaveBench: A Long-Horizon, Real-World Benchmark for Computer-Use Agents with Hybrid Interfaces <br> <sup><sub>*Wanli Li, Bowen Zhou, Yunyao Yu, Zhou Xu, Yifan Yang, Dongsheng Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.09426)\|[代码](https://github.com/weavebench/WeaveBench) |
| **[SaaS-Bench](https://github.com/UniPat-AI/SaaS-Bench)** | arXiv<br><sup>2026</sup> | SaaS-Bench: Can Computer-Use Agents Leverage Real-World SaaS to Solve Professional Workflows? <br> <sup><sub>*Kean Shi, Zihang Li, Tianyi Ma, Zengji Tu, Jialong Wu, Xinbo Xu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2605.15777)\|[代码](https://github.com/UniPat-AI/SaaS-Bench) |
| **[WindowsWorld](https://github.com/HITsz-TMG/WindowsWorld)** | arXiv<br><sup>2026</sup> | WindowsWorld: A Process-Centric Benchmark of Autonomous GUI Agents in Professional Cross-Application Environments <br> <sup><sub>*Jinchao Li, Yunxin Li, Chenrui Zhao, Zhenran Xu, Baotian Hu, Min Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2604.27776)\|[代码](https://github.com/HITsz-TMG/WindowsWorld) |
| **EntWorld** | arXiv<br><sup>2026</sup> | EntWorld: A Holistic Environment and Benchmark for Verifiable Enterprise GUI Agents <br> <sup><sub>*Ying Mo, Yu Bai, Dapeng Sun, Yuqian Shi, Yukai Miao, Li Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2601.17722)\|代码 |
| **[macOSWorld](https://github.com/showlab/macosworld)** | NeurIPS<br><sup>2025</sup> | macOSWorld: A Multilingual Interactive Benchmark for GUI Agents <br> <sup><sub>*Pei Yang, Hai Ci, Mike Zheng Shou*</sub></sup> | [论文](https://arxiv.org/abs/2506.04135)\|[代码](https://github.com/showlab/macosworld) |
| **[TheAgentCompany](https://github.com/TheAgentCompany/TheAgentCompany)** | NeurIPS<br><sup>2025</sup> | TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks <br> <sup><sub>*Frank F. Xu, Yufan Song, Boxuan Li, Yuxuan Tang, Kritanjali Jain, Mengxue Bao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2412.14161)\|[代码](https://github.com/TheAgentCompany/TheAgentCompany) |
| **[WindowsAgentArena](https://github.com/microsoft/WindowsAgentArena)** | ICML<br><sup>2025</sup> | Windows Agent Arena: Evaluating Multi-Modal OS Agents at Scale <br> <sup><sub>*Rogerio Bonatti, Dan Zhao, Francesco Bonacci, Dillon Dupont, Sara Abdali, Yinheng Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2409.08264)\|[代码](https://github.com/microsoft/WindowsAgentArena) |
| **[OSUniverse](https://github.com/agentsea/osuniverse)** | arXiv<br><sup>2025</sup> | OSUniverse: Benchmark for Multimodal GUI-navigation AI Agents <br> <sup><sub>*Mariya Davydova, Daniel Jeffries, Patrick Barker, Arturo Márquez Flores, Sinéad Ryan*</sub></sup> | [论文](https://arxiv.org/abs/2505.03570)\|[代码](https://github.com/agentsea/osuniverse) |
| **[WorldGUI](https://github.com/showlab/WorldGUI)** | arXiv<br><sup>2025</sup> | WorldGUI: An Interactive Benchmark for Desktop GUI Automation from Any Starting Point <br> <sup><sub>*Henry Hengyuan Zhao, Kaiming Yang, Wendi Yu, Difei Gao, Mike Zheng Shou*</sub></sup> | [论文](https://arxiv.org/abs/2502.08047)\|[代码](https://github.com/showlab/WorldGUI) |
| **[Spider2-V](https://github.com/xlang-ai/Spider2-V)** | NeurIPS<br><sup>2024</sup> | Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows? <br> <sup><sub>*Ruisheng Cao, Fangyu Lei, Haoyuan Wu, Jixuan Chen, Yeqiao Fu, Hongcheng Gao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2407.10956)\|[代码](https://github.com/xlang-ai/Spider2-V) |
| **[VideoGUI](https://github.com/showlab/videogui)** | NeurIPS<br><sup>2024</sup> | VideoGUI: A Benchmark for GUI Automation from Instructional Videos <br> <sup><sub>*Kevin Qinghong Lin, Linjie Li, Difei Gao, Qinchen WU, Mingyi Yan, Zhengyuan Yang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.10227)\|[代码](https://github.com/showlab/videogui) |
| **[OSWorld](https://github.com/xlang-ai/OSWorld)** | NeurIPS<br><sup>2024</sup> | OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments <br> <sup><sub>*Tianbao Xie, Danyang Zhang, Jixuan Chen, Xiaochuan Li, Siheng Zhao, Ruisheng Cao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2404.07972)\|[代码](https://github.com/xlang-ai/OSWorld) |
| **[AssistGUI](https://github.com/showlab/assistgui)** | CVPR<br><sup>2024</sup> | ASSISTGUI: Task-Oriented Desktop Graphical User Interface Automation <br> <sup><sub>*Difei Gao, Lei Ji, Zechen Bai, Mingyu Ouyang, Peiran Li, Dongxing Mao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2312.13108)\|[代码](https://github.com/showlab/assistgui) |
| **OmniACT** | ECCV<br><sup>2024</sup> | OmniACT: A Dataset and Benchmark for Enabling Multimodal Generalist Autonomous Agents for Desktop and Web <br> <sup><sub>*Raghav Kapoor, Yash Parag Butala, Melisa Russak, Jing Yu Koh, Kiran Kamble, Waseem Alshikh, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2402.17553)\|代码 |
| **[OfficeBench](https://github.com/zlwang-cs/OfficeBench)** | arXiv<br><sup>2024</sup> | OfficeBench: Benchmarking Language Agents across Multiple Applications for Office Automation <br> <sup><sub>*Zilong Wang, Yuedong Cui, Li Zhong, Zimin Zhang, Da Yin, Bill Yuchen Lin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2407.19056)\|[代码](https://github.com/zlwang-cs/OfficeBench) |


<h4 id="bench-cross">- 跨平台</h4>

| **名称** | **发表** | **标题** | **链接** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[OS-Omni](https://github.com/OS-Copilot/OS-Omni)** | NeurIPS<br><sup>2026</sup> | OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms <br> <sup><sub>*Hui Shen, Yunta Hsieh, Jianing Ma, Zhuoran Yin, Zhuhan Bao, Ziyuan Liu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2611.34232)\|[代码](https://github.com/OS-Copilot/OS-Omni) |
| **[GUITAR](https://github.com/sqzhang-lazy/GUITAR)** | NeurIPS<br><sup>2026</sup> | GUITAR: Structured Failure Diagnosis of GUI Agents via State Transitions <br> <sup><sub>*Shaoqing Zhang, Kehai Chen, Xuefeng Bai, Zhuosheng Zhang, Pengfei Zhang, Yang Xiang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2609.34113)\|[代码](https://github.com/sqzhang-lazy/GUITAR) |
| **Argus** | NeurIPS<br><sup>2026</sup> | Uncertainty Quantification for Computer-Use Agents: A Benchmark across Vision-Language Models and GUI Grounding Datasets <br> <sup><sub>*Divake Kumar, Sina Tayebati, Devashri Naik, Amanda Sofie Rios, Nilesh Ahuja, Omesh Tickoo, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2606.25760)\|代码 |
| **GUIDE** | CVPR<br><sup>2026</sup> | GUIDE: A Benchmark for Understanding and Assisting Users in Open-Ended GUI Tasks <br> <sup><sub>*Saelyne Yang, Jaesang Yu, Yi-Hao Peng, Kevin Qinghong Lin, Jae Won Cho, Yale Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2603.25864)\|[项目主页](https://guide-bench.github.io) |
| **[Graph2Eval](https://github.com/YurunChen/Graph2Eval)** | CVPR<br><sup>2026</sup> | Graph2Eval: Automatic Multimodal Task Generation for Agents via Knowledge Graphs <br> <sup><sub>*Yurun Chen, Xavier Hu, Yuhan Liu, Ziqi Wang, Zeyi Liao, Lin Chen, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2510.00507)\|[代码](https://github.com/YurunChen/Graph2Eval) |
| **NaturalGAIA** | ACL<br><sup>2026</sup> | NaturalGAIA: A Verifiable Benchmark and Hierarchical Framework for Long-Horizon GUI Tasks <br> <sup><sub>*Zihan Zheng, Tianle Cui, Taoran Wang, Fengtao Wang, Jiahui Pan, Lewei He, et al.*</sub></sup> | [论文](https://aclanthology.org/2026.acl-long.2207/)\|代码 |
| **[ComponentBench](https://github.com/TianchenGuan/ComponentBench)** | COLM<br><sup>2026</sup> | ComponentBench: Diagnosing Component-Level Failures in Computer-Use Agents <br> <sup><sub>*Tianchen Guan, Xinlei Lin, Royce Cheng-Yue, Xiangjun Wang, Shuyan Zhou*</sub></sup> | [论文](https://arxiv.org/abs/2608.18307)\|[代码](https://github.com/TianchenGuan/ComponentBench) |
| **[FedGUI](https://github.com/wwh0411/FedGUI)** | ACL Findings<br><sup>2026</sup> | FedGUI: Benchmarking Federated GUI Agents across Heterogeneous Platforms, Devices, and Operating Systems <br> <sup><sub>*Wenhao Wang, Haoting Shi, Mengying Yuan, Yiquan Lin, Panrong Tong, Hanzhang Zhou, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.14956)\|[代码](https://github.com/wwh0411/FedGUI) |
| **UniGUI-Bench** | EMNLP Findings<br><sup>2026</sup> | UniGUI-Bench: A Real-World Diagnostic Benchmark — What Capabilities Do GUI Agents Most Need? <br> <sup><sub>*Jiaxing Liu, Ruoqi Sun, Liya Ma, FengJiao Chen, Ziwen Wang, Xuezhi Cao*</sub></sup> | [论文](https://aclanthology.org/2026.findings-emnlp.2288/)\|[数据](https://huggingface.co/datasets/AGI-Eval/UniGUI-Bench) |
| **[CUA-Recovery](https://github.com/xu-hu-2002/CUA-Recovery)** | arXiv<br><sup>2026</sup> | CUA-Recovery: Benchmarking Error Recovery in Long-Horizon Computer-Use Agents <br> <sup><sub>*Xu Hu, Haoming Li, Yuxiang Wang, Jinxin Yang, Kangshuo Li, Licheng Wang, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2610.27645)\|[代码](https://github.com/xu-hu-2002/CUA-Recovery) |
| **ADeptS-Bench** | arXiv<br><sup>2026</sup> | ADeptS-Bench: Measuring the Trustworthiness of Computer Use Agents Across Devices <br> <sup><sub>*Joy Chen, Alejandro Castillejo Munoz, Pierluca D'Oro, Yuxuan Sun, Chloe Evans, Joseph Tighe*</sub></sup> | [论文](https://arxiv.org/abs/2608.26204)\|代码 |
| **[VisualAgentBench](https://github.com/THUDM/VisualAgentBench)** | ICLR<br><sup>2025</sup> | VisualAgentBench: Towards Large Multimodal Models as Visual Foundation Agents <br> <sup><sub>*Xiao Liu, Tianjie Zhang, Yu Gu, Iat Long Iong, Yifan Xu, Xixuan Song, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2408.06327)\|[代码](https://github.com/THUDM/VisualAgentBench) |
| **[GUI-World](https://github.com/Dongping-Chen/GUI-World)** | ICLR<br><sup>2025</sup> | GUI-World: A Video Benchmark and Dataset for Multimodal GUI-oriented Understanding <br> <sup><sub>*Dongping Chen, Yue Huang, Siyuan Wu, Jingyu Tang, Liuyi Chen, Yilin Bai, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2406.10819)\|[代码](https://github.com/Dongping-Chen/GUI-World) |
| **[AgentStudio](https://github.com/SkyworkAI/agent-studio)** | ICLR<br><sup>2025</sup> | AgentStudio: A Toolkit for Building General Virtual Agents <br> <sup><sub>*Longtao Zheng, Zhiyuan Huang, Zhenghai Xue, Xinrun Wang, Bo An, Shuicheng Yan*</sub></sup> | [论文](https://arxiv.org/abs/2403.17918)\|[代码](https://github.com/SkyworkAI/agent-studio) |
| **[CRAB](https://github.com/camel-ai/crab)** | ACL Findings<br><sup>2025</sup> | CRAB: Cross-environment Agent Benchmark for Multimodal Language Model Agents <br> <sup><sub>*Tianqi Xu, Linyao Chen, Dai-Jie Wu, Yanjun Chen, Zecheng Zhang, Xiang Yao, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2407.01511)\|[代码](https://github.com/camel-ai/crab) |


<h4 id="bench-grounding">- GUI 定位与理解</h4>

> ScreenSpot、ScreenSpot-v2 和 OSWorld-G 分别随 SeeClick、OS-Atlas 和 Jedi 一同发布（见 [GUI 定位](#gui-grounding)）。

| **名称** | **发表** | **标题** | **链接** |
| :------: | :------: | :----------------------------------------------------------- | :------: |
| **[MedSPOT](https://github.com/Tajamul21/MedSPOT)** | ECCV<br><sup>2026</sup> | MedSPOT: A Workflow-Aware Sequential Grounding Benchmark for Clinical GUI <br> <sup><sub>*Rozain Shakeel, Abdul Ali, Muneeb Ganie, Tausifa Jan Saleem, Tajamul Ashraf*</sub></sup> | [论文](https://arxiv.org/abs/2603.19993)\|[代码](https://github.com/Tajamul21/MedSPOT) |
| **MPR-GUI-Bench** | ACL<br><sup>2026</sup> | MPR-GUI: Benchmarking and Enhancing Multilingual Perception and Reasoning in GUI Agents <br> <sup><sub>*Ruihan Chen, Qiming Li, Xiaocheng Feng, Weihong Zhong, Xiaoliang Yang, Yuxuan Gu, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2512.00756)\|代码 |
| **IGG** | EMNLP<br><sup>2026</sup> | IGG: A Benchmark for Interactive GUI Grounding under Visibility Constraints <br> <sup><sub>*Kyeongseon Kim, Jiyeon Son, Tae-Hyun Oh*</sub></sup> | [论文](https://arxiv.org/abs/2610.32536)\|[项目主页](https://igg-bench.github.io/) |
| **ScreenHaystack** | EMNLP<br><sup>2026</sup> | ScreenHaystack: Finding Blind Zones in GUI Grounding <br> <sup><sub>*Chenyue Li, Xiaoxiao Sun, Yubo Deng, Qinlin Zhao, Serena Yeung-Levy, Yuhui Zhang*</sub></sup> | [论文](https://arxiv.org/abs/2609.32036)\|代码 |
| **[GUI-Primitives](https://github.com/Abrar2652/gui-primitives)** | EMNLP<br><sup>2026</sup> | GUI-Primitives: Diagnosing Spatial Reasoning Failures in Vision-Language GUI Grounding <br> <sup><sub>*Md Abrar Jahin, Md Rizwan Parvez*</sub></sup> | [论文](https://arxiv.org/abs/2608.21832)\|[代码](https://github.com/Abrar2652/gui-primitives) |
| **AniMINT** | ACL Findings<br><sup>2026</sup> | Beyond Screenshots: Evaluating VLMs’ Understanding of UI Animations <br> <sup><sub>*Chen Liang, Xirui Jiang, Naihao Deng, Eytan Adar, Anhong Guo*</sub></sup> | [论文](https://aclanthology.org/2026.findings-acl.629/)\|代码 |
| **Desktop-Delta Bench** | arXiv<br><sup>2026</sup> | Desktop-Delta Bench: Do Computer-Use Models Understand Desktop GUI Transitions? <br> <sup><sub>*Abhishek Pillai, Samir Kumar Nayak, Yuan Chen*</sub></sup> | [论文](https://arxiv.org/abs/2607.26041)\|代码 |
| **DragOn** | arXiv<br><sup>2026</sup> | DragOn: A Benchmark and Dataset for Drag-Based GUI Interactions <br> <sup><sub>*Nathan Bout, Maxime Langevin, Ronan Riochet*</sub></sup> | [论文](https://arxiv.org/abs/2606.06322)\|代码 |
| **[WinDeskGround](https://github.com/ZZZhr-1/WinDeskGround)** | arXiv<br><sup>2026</sup> | WinDeskGround: A Benchmark for Robust GUI Grounding in Complex Multi-Window Desktop Environments <br> <sup><sub>*Haoren Zhao, Tianyi Chen, Zhen Wang*</sub></sup> | [论文](https://arxiv.org/abs/2605.16402)\|[代码](https://github.com/ZZZhr-1/WinDeskGround) |
| **[FineState-Bench](https://github.com/FengxianJi/FineState-Bench)** | arXiv<br><sup>2026</sup> | FineState-Bench: Benchmarking State-Conditioned Grounding for Fine-grained GUI State Setting <br> <sup><sub>*Fengxian Ji, Jingpu Yang, Zirui Song, Yuanxi Wang, Zhexuan Cui, Yuke Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.27974)\|[代码](https://github.com/FengxianJi/FineState-Bench) |
| **[AutoGUI-v2](https://github.com/ZJULiHongxin/AutoGUI-v2)** | arXiv<br><sup>2026</sup> | AutoGUI-v2: A Comprehensive Multi-Modal GUI Functionality Understanding Benchmark <br> <sup><sub>*Hongxin Li, Xiping Wang, Jingran Su, Zheng Ju, Yuntao Chen, Qing Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2604.24441)\|[代码](https://github.com/ZJULiHongxin/AutoGUI-v2) |
| **GUI-Perturbed** | arXiv<br><sup>2026</sup> | GUI-Perturbed: Domain Randomization Reveals Systematic Brittleness in GUI Grounding Models <br> <sup><sub>*Yangyue Wang, Harshvardhan Sikka, Yash Mathur, Tony Zhou, Jinu Nyachhyon, Pranav Guruprasad*</sub></sup> | [论文](https://arxiv.org/abs/2604.14262)\|代码 |
| **UI-Vision** | ICML<br><sup>2025</sup> | UI-Vision: A Desktop-centric GUI Benchmark for Visual Perception and Interaction <br> <sup><sub>*Shravan Nayak, Xiangru Jian, Kevin Qinghong Lin, Juan A. Rodriguez, Montek Kalsi, Rabiul Awal, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2503.15661)\|代码 |
| **[ScreenSpot-Pro](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding)** | ACM MM<br><sup>2025</sup> | ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use <br> <sup><sub>*Kaixin Li, Ziyang Meng, Hongzhan Lin, Ziyang Luo, Yuchen Tian, Jing Ma, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2504.07981)\|[代码](https://github.com/likaixin2000/ScreenSpot-Pro-GUI-Grounding) |
| **[MMBench-GUI](https://github.com/open-compass/MMBench-GUI)** | arXiv<br><sup>2025</sup> | MMBench-GUI: Hierarchical Multi-Platform Evaluation Framework for GUI Agents <br> <sup><sub>*Xuehui Wang, Zhenyu Wu, JingJing Xie, Zichen Ding, Bowen Yang, Zehao Li, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2507.19478)\|[代码](https://github.com/open-compass/MMBench-GUI) |
| **[WebUI](https://github.com/js0nwu/webui)** | CHI<br><sup>2023</sup> | WebUI: A Dataset for Enhancing Visual UI Understanding with Web Semantics <br> <sup><sub>*Jason Wu, Siyan Wang, Siman Shen, Yi-Hao Peng, Jeffrey Nichols, Jeffrey P. Bigham*</sub></sup> | [论文](https://arxiv.org/abs/2301.13280)\|[代码](https://github.com/js0nwu/webui) |
| **MoTIF** | ECCV<br><sup>2022</sup> | A Dataset for Interactive Vision-Language Navigation with Unknown Command Feasibility <br> <sup><sub>*Andrea Burns, Deniz Arsan, Sanjna Agrawal, Ranjitha Kumar, Kate Saenko, Bryan A. Plummer*</sub></sup> | [论文](https://arxiv.org/abs/2202.02312)\|代码 |
| **ScreenQA** | arXiv<br><sup>2022</sup> | ScreenQA: Large-Scale Question-Answer Pairs over Mobile App Screenshots <br> <sup><sub>*Yu-Chung Hsiao, Fedir Zubach, Gilles Baechler, Srinivas Sunkara, Victor Carbune, Jason Lin, et al.*</sub></sup> | [论文](https://arxiv.org/abs/2209.08199)\|代码 |
| **Screen2Words** | UIST<br><sup>2021</sup> | Screen2Words: Automatic Mobile UI Summarization with Multimodal Learning <br> <sup><sub>*Bryan Wang, Gang Li, Xin Zhou, Zhourong Chen, Tovi Grossman, Yang Li*</sub></sup> | [论文](https://arxiv.org/abs/2108.03353)\|代码 |
| **Widget Captioning** | EMNLP<br><sup>2020</sup> | Widget Captioning: Generating Natural Language Description for Mobile User Interface Elements <br> <sup><sub>*Yang Li, Gang Li, Luheng He, Jingjie Zheng, Hong Li, Zhiwei Guan*</sub></sup> | [论文](https://arxiv.org/abs/2010.04295)\|[数据](https://github.com/google-research-datasets/widget-caption) |


</details>


--------------------------------------------------------------------------------------


<h2 id="projects">🛠️ 开源项目</h2>

| **项目** | **简介** |
| :------ | :------ |
| [browser-use](https://github.com/browser-use/browser-use) ![GitHub stars](https://img.shields.io/github/stars/browser-use/browser-use?style=social) | 让网站可被 AI 智能体访问；LLM 驱动的浏览器自动化 |
| [UI-TARS-desktop](https://github.com/bytedance/UI-TARS-desktop) ![GitHub stars](https://img.shields.io/github/stars/bytedance/UI-TARS-desktop?style=social) | 基于 UI-TARS 模型的桌面应用与 Agent TARS 技术栈 |
| [Agent S](https://github.com/simular-ai/Agent-S) ![GitHub stars](https://img.shields.io/github/stars/simular-ai/Agent-S?style=social) | 开源的计算机使用智能体框架（Agent S / S2 / S3） |
| [UFO](https://github.com/microsoft/UFO) ![GitHub stars](https://img.shields.io/github/stars/microsoft/UFO?style=social) | 微软面向 UI 的智能体 / Windows 桌面 AgentOS |
| [Mobile-Agent](https://github.com/X-PLUG/MobileAgent) ![GitHub stars](https://img.shields.io/github/stars/X-PLUG/MobileAgent?style=social) | Mobile-Agent 系列（v1/v2/v3、-E、PC-Agent、GUI-Owl） |
| [OmniParser](https://github.com/microsoft/OmniParser) ![GitHub stars](https://img.shields.io/github/stars/microsoft/OmniParser?style=social) | 面向纯视觉 GUI 智能体的屏幕解析工具（含 OmniTool） |
| [Cua](https://github.com/trycua/cua) ![GitHub stars](https://img.shields.io/github/stars/trycua/cua?style=social) | 计算机使用智能体的开源基础设施（沙箱、SDK） |
| [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) ![GitHub stars](https://img.shields.io/github/stars/OpenInterpreter/open-interpreter?style=social) | 计算机的自然语言接口 |
| [Self-Operating Computer](https://github.com/OthersideAI/self-operating-computer) ![GitHub stars](https://img.shields.io/github/stars/OthersideAI/self-operating-computer?style=social) | 让多模态模型操作计算机的框架 |
| [Midscene.js](https://github.com/web-infra-dev/midscene) ![GitHub stars](https://img.shields.io/github/stars/web-infra-dev/midscene?style=social) | 视觉驱动的 UI 自动化，支持 Web、Android 等 |
| [Skyvern](https://github.com/Skyvern-AI/skyvern) ![GitHub stars](https://img.shields.io/github/stars/Skyvern-AI/skyvern?style=social) | 结合 LLM 与计算机视觉的浏览器工作流自动化 |
| [Stagehand](https://github.com/browserbase/stagehand) ![GitHub stars](https://img.shields.io/github/stars/browserbase/stagehand?style=social) | AI 浏览器自动化框架 |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) ![GitHub stars](https://img.shields.io/github/stars/microsoft/playwright-mcp?style=social) | 向 LLM 提供浏览器自动化能力的 MCP 服务器 |
| [Computer Use OOTB](https://github.com/showlab/computer_use_ootb) ![GitHub stars](https://img.shields.io/github/stars/showlab/computer_use_ootb?style=social) | 开箱即用的 Windows 与 macOS GUI 智能体 |
| [OSWorld](https://github.com/xlang-ai/OSWorld) ![GitHub stars](https://img.shields.io/github/stars/xlang-ai/OSWorld?style=social) | 面向多模态智能体的真实计算机基准与环境 |
| [AndroidWorld](https://github.com/google-research/android_world) ![GitHub stars](https://img.shields.io/github/stars/google-research/android_world?style=social) | 动态 Android 基准测试环境 |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) ![GitHub stars](https://img.shields.io/github/stars/ServiceNow/BrowserGym?style=social) | 统一多个 Web 智能体基准的 Gym 环境 |


<h2 id="products">🏢 商业系统</h2>

| **机构** | **系统** |
| :------ | :------ |
| Anthropic | [Claude Computer Use](https://www.anthropic.com/news/3-5-models-and-computer-use) |
| OpenAI | [Computer-Using Agent (Operator)](https://openai.com/index/computer-using-agent/) |
| Google DeepMind | [Gemini 2.5 Computer Use](https://blog.google/technology/google-deepmind/gemini-computer-use-model/) |
| Google DeepMind | [Project Mariner](https://deepmind.google/models/project-mariner/) |


--------------------------------------------------------------------------------------


<h2 id="reference">📎 相关 Awesome 列表</h2>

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


<h2>🤝 参与贡献</h2>

欢迎贡献！请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解条目格式，然后提交 PR 或 issue。


<h2>⭐ Star 历史</h2>

[![Star History Chart](https://api.star-history.com/svg?repos=farewellIamLoser/awesome-gui-agent&type=date&legend=top-left)](https://www.star-history.com/#farewellIamLoser/awesome-gui-agent&type=date&legend=top-left)
