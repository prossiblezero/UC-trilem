<div align="center">

<h1>UC-TriLEM</h1>

<h3>Usability-Calibrated Triangular Lesion Evolution Memory<br/>for Longitudinal Pulmonary CT Classification</h3>

<p>
  <a href="#news"><img src="https://img.shields.io/badge/AAAI_2027-Accepted-1E3A8A?style=for-the-badge" alt="AAAI 2027 Accepted" /></a>
  <img src="https://img.shields.io/badge/PyTorch-2.11-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch 2.11" />
  <img src="https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10" />
  <a href="./docs/README.zh-CN.md"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-0F766E?style=for-the-badge" alt="简体中文文档" /></a>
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
  <sup>1</sup>School of Software, Dalian University of Technology &nbsp;&nbsp;·&nbsp;&nbsp;
  <sup>2</sup>School of Engineering, University of Warwick<br/>
  <sub><sup>*</sup>Corresponding Author</sub>
</p>

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="./docs/README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#news">News</a> ·
  <a href="#overview">Overview</a> ·
  <a href="#method">Method</a> ·
  <a href="#results">Results</a> ·
  <a href="#datasets">Datasets</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#citation">Citation</a> ·
  <a href="#contact">Contact</a>
</p>

</div>

---

<p align="center">
  <img src="./assets/uc-trilem-overview.png" width="96%" alt="UC-TriLEM Framework Architecture" />
</p>

<p align="center">
  <em>Figure 1. Overview of <strong>UC-TriLEM</strong>. A shared 3D ResNeXt encodes three serial CT visits into lesion-centered tokens with localization confidence, organizes adjacent and long-range changes as an interval-aware temporal triangle with calibrated usability, and disentangles progression evidence from scan-to-scan noise via consistency-guided gated fusion.</em>
</p>

---

<a id="news"></a>

## 📣 News

- **[AAAI 2027]** 🎉 **UC-TriLEM** has been accepted to the **41st Annual AAAI Conference on Artificial Intelligence (AAAI-27)**!
- **[Release]** Project overview, dataset access guidelines, and repository skeleton are live. Full training and inference code will be released upon camera-ready finalization.

<a id="overview"></a>

## ✨ Overview & Highlights

Longitudinal chest CT captures lesion evolution that is critical for distinguishing malignant from benign pulmonary nodules. Yet existing longitudinal models often overlook irregular follow-up intervals, treat every pairwise comparison with equal reliability, and lack structured temporal reasoning.

**UC-TriLEM** addresses these challenges from three serial CT scans (T<sub>0</sub>, T<sub>1</sub>, T<sub>2</sub>):

- **Confidence-Aware Lesion Tokenization:** Distills dense 3D volumetric features into compact lesion object tokens paired with explicit localization confidence.
- **Interval-Aware Triangular Memory:** Jointly models short-range adjacent changes (T<sub>0</sub> → T<sub>1</sub>, T<sub>1</sub> → T<sub>2</sub>) and long-range cumulative evolution (T<sub>0</sub> → T<sub>2</sub>) as a closed temporal triangle.
- **Usability Calibration:** Dynamically estimates how informative and reliable each pairwise comparison is given its elapsed follow-up interval and evolution cues.
- **Growth–Noise Disentanglement & Clinical Value:** Leverages triangle consistency to separate true malignant progression from scan-to-scan noise, outperforming SOTA across both long- and short-interval cohorts and assisting radiologists by reducing false-positive assessments on benign nodules.

<a id="method"></a>

## 🧠 Method

Given three 64 × 64 × 64 nodule-centered 3D CT patches and their inter-visit intervals, UC-TriLEM performs malignancy prediction through three coupled modules:

| Module | Full Name | Core Role |
| :--- | :--- | :--- |
| **LOT** | **Lesion Object Tokenization** | Extracts lesion-centered object tokens and localization confidence from a shared-weight 3D ResNeXt backbone. |
| **UCTEM** | **Usability-Calibrated Triangular Evolution Memory** | Encodes elapsed time intervals across the triangle (T<sub>0</sub> → T<sub>1</sub>, T<sub>1</sub> → T<sub>2</sub>, T<sub>0</sub> → T<sub>2</sub>) and calibrates the usability of each pairwise comparison. |
| **CGGNDF** | **Consistency-Guided Growth–Noise Disentangled Fusion** | Exploits cross-edge agreement within the triangle to separate progression-oriented evidence from suspicious scan-to-scan variation via learned gated fusion. |

<a id="results"></a>

## 📊 Main Results

Performance is reported as **mean (%)** under **stratified 5-fold cross-validation** on both long-interval (`NLST-LIPN`) and short-interval (`P-SIPN`) longitudinal cohorts:

| Cohort | Type | Nodules | Mean Interval | Accuracy (%) | ROC AUC (%) | F1 (%) | Precision (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **NLST-LIPN** | Public (NLST-derived) | 414 | 369 days | 82.38 | **83.54** | 80.13 | 88.18 |
| **P-SIPN** | Private Clinical | 214 | 121 days | 96.27 | **97.48** | 95.06 | 96.47 |

> [!TIP]
> In our reader study, combining **UC-TriLEM** predictions with radiologists' assessments provides complementary clinical value—especially by reducing false-positive judgments on benign nodules under limited temporal context.

<a id="datasets"></a>

## 🗂️ Datasets & Access

### 1. NLST-LIPN (Long-Interval Cohort)

Curated from the National Lung Screening Trial (NLST), **NLST-LIPN** comprises **414 pulmonary nodules**, each with **3 serial CT visits** and a mean adjacent interval of **369 days**.

- **Study Subset:** [PNTraj](https://github.com/syaxx0819/PNTraj) shares data for a subset of the NLST participants included in this study.
- **Source CT Scans:** Official raw CT volumes are available via the [NLST Collection on TCIA](https://www.cancerimagingarchive.net/collection/nlst/) under **Data Access**.

> [!NOTE]
> Reproducing the complete **NLST-LIPN** cohort from raw TCIA scans additionally requires the study's nodule selection records, longitudinal visit associations, and diagnostic labels.

### 2. P-SIPN (Short-Interval Cohort)

**P-SIPN** is a private clinical short-interval cohort containing **214 pulmonary nodules** with a mean adjacent follow-up interval of **121 days**. Due to clinical privacy and institutional regulations, raw scans are not publicly redistributable.

<a id="roadmap"></a>

## 📁 Repository Structure & Roadmap

```text
UC-trilem/
├── assets/                 # Architecture figures and visual assets
├── configs/                # Training and evaluation configurations
├── data/                   # Dataset loaders and preprocessing pipelines
├── docs/
│   └── README.zh-CN.md     # Simplified Chinese documentation
├── models/                 # UC-TriLEM architecture (LOT, UCTEM, CGGNDF)
├── scripts/                # Training, evaluation, and inference entry points
├── utils/                  # Metrics, logging, and shared utilities
└── README.md               # English documentation
```

### Release Checklist

- [x] Paper accepted to **AAAI 2027**
- [x] Project homepage, architecture overview, and dataset access guide
- [ ] Core model implementation (`models/`) & experiment configs (`configs/`)
- [ ] Training, 5-fold cross-validation, and evaluation scripts (`scripts/`)
- [ ] Pretrained weights & reproduction instructions

<a id="citation"></a>

## 📝 Citation

If you find **UC-TriLEM** useful for your research, please consider starring ⭐ this repository and citing our paper:

```bibtex
@inproceedings{zhao2027uctrilem,
  author    = {Zhao, Liang and Du, Zhanghao and Wu, Mingyang and Shao, Yu and Ma, Shubin and Wang, Xinyu and Ling, Huixuan and Wu, Lin Yuanbo},
  title     = {{UC-TriLEM}: Usability-Calibrated Triangular Lesion Evolution Memory for Longitudinal Pulmonary {CT} Classification},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

### 📚 Related Team Publications

Our research group has a sustained line of work on longitudinal pulmonary CT analysis:

- **IEEE BIBM 2025** — [Time-Sequential Lung CT Image Dynamic Registration Model with Weakly Supervised Learning](https://ieeexplore.ieee.org/abstract/document/11356549)
- **IEEE BIBM 2023** — [Enhancing Longitudinal Medical Image Segmentation through Spatial-temporal Fusion](https://ieeexplore.ieee.org/abstract/document/10385698/)
- **IEEE BIBM 2022** — [Time-series lung cancer CT dataset](https://ieeexplore.ieee.org/abstract/document/9995198)

<details>
<summary><b>Click to expand BibTeX entries for related team publications</b></summary>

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

## 🤝 Contact

For questions regarding **UC-TriLEM**, dataset access, or experimental details, please feel free to reach out via email:

- **Email:** [python@mail.dlut.edu.cn](mailto:python@mail.dlut.edu.cn)

---

<div align="center">
  <sub>School of Software, Dalian University of Technology &amp; School of Engineering, University of Warwick</sub>
</div>
