<div align="center">

<h1>UC-TriLEM</h1>

<h3>面向纵向肺部 CT 分类的可用性校准三角病灶演化记忆</h3>

<p>
  <a href="#news"><img src="https://img.shields.io/badge/AAAI_2027-Accepted-1E3A8A?style=for-the-badge" alt="AAAI 2027 录用" /></a>
  <img src="https://img.shields.io/badge/PyTorch-2.11-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch 2.11" />
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10" />
  <a href="../README.md"><img src="https://img.shields.io/badge/Docs-English-0F766E?style=for-the-badge" alt="English Documentation" /></a>
</p>

<p>
  <strong>Liang Zhao</strong><sup>1*</sup>,
  <strong>Zhanghao Du</strong><sup>1</sup>,
  <strong>Mingyang Wu</strong><sup>1</sup>,
  <strong>Yu Shao</strong><sup>1</sup>,
  <strong>Shubin Ma</strong><sup>1</sup>,
  <strong>Xinyu Wang</strong><sup>1</sup>,
  <strong>Huixuan Ling</strong><sup>1</sup>,
  <strong>Lin Yuanbo Wu</strong><sup>2</sup>
</p>

<p>
  <sup>1</sup>大连理工大学软件学院 &nbsp;&nbsp;·&nbsp;&nbsp;
  <sup>2</sup>华威大学工程学院<br/>
  <sub><sup>*</sup>通讯作者</sub>
</p>

<p>
  <a href="../README.md">English</a> &nbsp;|&nbsp; <strong>简体中文</strong>
</p>

<p>
  <a href="#news">最新动态</a> ·
  <a href="#overview">研究亮点</a> ·
  <a href="#method">方法概览</a> ·
  <a href="#results">实验结果</a> ·
  <a href="#datasets">数据获取</a> ·
  <a href="#roadmap">仓库与进展</a> ·
  <a href="#citation">引用与相关工作</a> ·
  <a href="#contact">联系方式</a>
</p>

</div>

---

<p align="center">
  <img src="../assets/uc-trilem-overview.png" width="96%" alt="UC-TriLEM 框架架构图" />
</p>

<p align="center">
  <em>图 1. <strong>UC-TriLEM</strong> 整体架构。共享权重的 3D ResNeXt 编码三次纵向 CT 随访特征，经由病灶对象标记化提取带定位置信度的病灶表征，将相邻与跨期演化组织为时间间隔感知的三角形记忆并校准每条边的可用性，最后通过一致性引导的门控机制解耦融合进展证据与扫描噪声。</em>
</p>

---

<a id="news"></a>

## 📣 最新动态

- **[AAAI 2027]** 🎉 **UC-TriLEM** 已被人工智能顶级会议 **AAAI 2027（AAAI-27）** 正式录用！
- **[开源进展]** 项目主页、数据获取指南及代码目录骨架已上线，完整训练与推理代码将在终稿定稿后陆续开源。

<a id="overview"></a>

## ✨ 研究背景与核心亮点

纵向胸部 CT 能够捕捉肺结节随时间推移的形态与密度演变，是鉴别良恶性结节的关键依据。然而，现有纵向建模方法往往忽视不规则随访时间间隔、对所有时间点两两比较一视同仁，且缺乏结构化的时序证据组织能力。

**UC-TriLEM** 基于三次连续随访 CT（T<sub>0</sub>, T<sub>1</sub>, T<sub>2</sub>）实现了时间间隔感知的恶性风险预测：

- **置信度感知的病灶对象标记化：** 将稠密 3D 特征提炼为以病灶为中心的紧凑对象标记（Lesion Object Tokens），并显式估计定位置信度。
- **时间间隔感知的三角演化记忆：** 将相邻短期变化（T<sub>0</sub> → T<sub>1</sub>、T<sub>1</sub> → T<sub>2</sub>）与跨期累积变化（T<sub>0</sub> → T<sub>2</sub>）组织为闭合时序三角形，统一建模多尺度演化线索。
- **演化边可用性校准：** 结合随访时间间隔与演化特征，动态评估每组比较的可靠程度与信息价值，抑制低质或失配随访带来的干扰。
- **生长—噪声解耦与临床价值：** 利用三角形一致性区分真实恶性进展与扫描间伪影噪声；在长间隔与短间隔两个队列上均取得领先性能，且在阅片者研究中能有效辅助放射科医师降低良性结节的假阳性误判。

<a id="method"></a>

## 🧠 方法概览

模型以每次随访中以结节为中心的 64 × 64 × 64 三维 CT 图像块及随访时间间隔为输入，由三个紧密耦合的核心模块组成：

| 模块缩写 | 模块全称 | 核心机制 |
| :--- | :--- | :--- |
| **LOT** | **病灶对象标记化**<br/>*Lesion Object Tokenization* | 基于共享权重的 3D ResNeXt 骨干提取以病灶为中心的表征标记，并输出定位置信度。 |
| **UCTEM** | **可用性校准三角演化记忆**<br/>*Usability-Calibrated Triangular Evolution Memory* | 联合建模相邻变化（T<sub>0</sub> → T<sub>1</sub>、T<sub>1</sub> → T<sub>2</sub>）与首末累积变化（T<sub>0</sub> → T<sub>2</sub>），编码随访间隔并校准各条演化边的可用性权重。 |
| **CGGNDF** | **一致性引导的生长—噪声解耦融合**<br/>*Consistency-Guided Growth–Noise Disentangled Fusion* | 借助三角形内部跨边一致性分离进展证据与可疑扫描差异，并通过可学习门控完成最终融合预测。 |

<a id="results"></a>

## 📊 实验结果

下表报告在长间隔公开衍生队列（`NLST-LIPN`）与短间隔临床私有队列（`P-SIPN`）上 **分层五折交叉验证** 的平均性能（%）：

| 队列名称 | 队列类型 | 结节数量 | 平均相邻间隔 | Accuracy (%) | ROC AUC (%) | F1 (%) | Precision (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **NLST-LIPN** | 公开衍生（NLST） | 414 | 369 天 | 82.38 | **83.54** | 80.13 | 88.18 |
| **P-SIPN** | 私有临床队列 | 214 | 121 天 | 96.27 | **97.48** | 95.06 | 96.47 |

> [!TIP]
> 在阅片者研究（Reader Study）中，**UC-TriLEM** 与放射科医师判断形成显著互补，尤其在时序上下文有限的场景下，能够有效减少对良性结节的假阳性判断。

<a id="datasets"></a>

## 🗂️ 数据获取

### 1. NLST-LIPN（长间隔随访队列）

**NLST-LIPN** 是从美国国家肺癌筛查试验（NLST）筛选构建的长间隔随访队列，包含 **414 个肺结节**，每个结节具备 **3 次随访 CT**，相邻随访平均间隔为 **369 天**。

- **研究纳入的部分患者数据：** [PNTraj](https://github.com/syaxx0819/PNTraj) 已公开本研究实际纳入的部分 NLST 患者数据。
- **原始 CT 影像下载：** 可前往 [癌症影像档案库（TCIA）NLST 专页](https://www.cancerimagingarchive.net/collection/nlst/) 的 **Data Access** 栏目获取官方原始数据。

> [!NOTE]
> 如需基于 TCIA 原始影像完整重建 **NLST-LIPN** 队列，还需配合本研究的结节筛选记录、跨时间点随访匹配关系及诊断标签。

### 2. P-SIPN（短间隔随访队列）

**P-SIPN** 为本研究的私有临床短间隔随访队列，包含 **214 个肺结节**，相邻随访平均间隔为 **121 天**。受临床隐私与伦理规范限制，原始影像暂不公开分发。

<a id="roadmap"></a>

## 📁 仓库目录与开源计划

```text
UC-trilem/
├── assets/                 # README 架构图与可视化资源
├── configs/                # 训练与评估实验配置
├── data/                   # 数据集加载与预处理代码
├── docs/
│   └── README.zh-CN.md     # 简体中文文档
├── models/                 # UC-TriLEM 模型架构（LOT / UCTEM / CGGNDF）
├── scripts/                # 训练、验证与推理入口脚本
├── utils/                  # 评估指标、日志与公共工具
└── README.md               # 英文主文档
```

### 开源进度

- [x] 论文被 **AAAI 2027** 录用
- [x] 发布项目主页、框架说明与数据获取指南
- [ ] 开源核心模型代码（`models/`）与实验配置（`configs/`）
- [ ] 开源训练、五折交叉验证与评估脚本（`scripts/`）
- [ ] 发布预训练权重与复现说明

<a id="citation"></a>

## 📝 引用与团队相关工作

如果 **UC-TriLEM** 对您的研究有所帮助，欢迎点亮 ⭐ Star 并引用本论文：

```bibtex
@inproceedings{zhao2027uctrilem,
  author    = {Zhao, Liang and Du, Zhanghao and Wu, Mingyang and Shao, Yu and Ma, Shubin and Wang, Xinyu and Ling, Huixuan and Wu, Lin Yuanbo},
  title     = {{UC-TriLEM}: Usability-Calibrated Triangular Lesion Evolution Memory for Longitudinal Pulmonary {CT} Classification},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

### 📚 团队纵向肺部 CT 系列工作

- **IEEE BIBM 2025** — [Time-Sequential Lung CT Image Dynamic Registration Model with Weakly Supervised Learning](https://ieeexplore.ieee.org/abstract/document/11356549)
- **IEEE BIBM 2023** — [Enhancing Longitudinal Medical Image Segmentation through Spatial-temporal Fusion](https://ieeexplore.ieee.org/abstract/document/10385698/)
- **IEEE BIBM 2022** — [Time-series lung cancer CT dataset](https://ieeexplore.ieee.org/abstract/document/9995198)

<details>
<summary><b>点击展开团队相关论文 BibTeX</b></summary>

```bibtex
@inproceedings{shao2025timesequential,
  author    = {Shao, Yu and Wang, Xinyu and Ouyang, Mengru and Jia, Chaoran and Zhao, Liang},
  title     = {Time-Sequential Lung {CT} Image Dynamic Registration Model with Weakly Supervised Learning},
  booktitle = {2025 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  year      = {2025},
  pages     = {1173--1178},
  doi       = {10.1109/BIBM66473.2025.11356549}
}

@inproceedings{zhao2023longitudinal,
  author    = {Zhao, Liang and Jia, Chaoran and Shao, Yu and Gang, Zhanxin and Lin, Rui and Ma, Ruixin},
  title     = {Enhancing Longitudinal Medical Image Segmentation through Spatial-temporal Fusion},
  booktitle = {2023 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  year      = {2023},
  pages     = {1740--1745},
  doi       = {10.1109/BIBM58861.2023.10385698}
}

@inproceedings{zhao2022timeseries,
  author    = {Zhao, Liang and Shao, Yu and Jia, Chaoran and Ma, Jiajun},
  title     = {Time-series lung cancer {CT} dataset},
  booktitle = {2022 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  year      = {2022},
  pages     = {3914--3915},
  doi       = {10.1109/BIBM55620.2022.9995198}
}
```

</details>

<a id="contact"></a>

## 🤝 联系方式

如果您对 **UC-TriLEM**、数据获取或实验复现有任何疑问，欢迎随时通过邮件联系我们：

- **邮箱：** [python@mail.dlut.edu.cn](mailto:python@mail.dlut.edu.cn)

---

<div align="center">
  <sub>大连理工大学软件学院 &amp; 华威大学工程学院</sub>
</div>
