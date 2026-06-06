# Traditional vs ML-Based Intrusion Detection Systems in IoT Environments

> A reproducible Python benchmarking framework comparing rule-based IDS against supervised machine learning classifiers across five network security datasets.

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Overview

This project implements a controlled benchmarking pipeline to evaluate whether **Machine Learning-based Intrusion Detection Systems (IDS)** provide measurable improvements in detection accuracy and adaptability over **traditional rule-based IDS** in IoT network environments.

**Research Question:** To what extent do ML-based IDS improve detection accuracy and adaptability of security monitoring in IoT networks compared with traditional rule-based IDS approaches?

**Result:** ML classifiers consistently and substantially outperform the rule-based baseline across all five evaluated datasets, with ensemble methods (Random Forest, Gradient Boosting) achieving the strongest and most stable performance.

This was completed as part of **Computing Science Studio 2 (41079)** at the University of Technology Sydney.

---

## Key Results

| Dataset | Rule-Based F1 | Decision Tree F1 | Random Forest F1 | Gradient Boosting F1 |
|---|---|---|---|---|
| RT-IoT2022 | 0.0084 | 0.9993 | 0.9996 | **0.9998** |
| NSL-KDD | 0.6605 | **0.8101** | 0.7536 | 0.7832 |
| UNSW-NB15 | 0.5405 | 0.7272 | 0.7324 | **0.7537** |
| CIC-IDS2017 | 0.4792 | 0.9955 | **0.9971** | 0.9952 |
| CICIoT2023 | 0.3677 | 0.9321 | **0.9537** | 0.9518 |

> Weighted F1-score used as the primary metric to account for class imbalance.

---

## Project Structure

```
Traditional-vs-ML-IDS/
│
├── ids_comparison.py          # RT-IoT2022 pipeline
├── ids_nsl_kdd.py             # NSL-KDD pipeline
├── ids_unsw_nb15.py           # UNSW-NB15 pipeline
├── ids_cic_ids2017.py         # CIC-IDS2017 pipeline
├── ids_cic_iot2023.py         # CICIoT2023 pipeline
│
├── datasets/
│   ├── rt_iot2022/            # Place RT_IOT2022.csv here
│   ├── nsl_kdd/               # Place KDDTrain+.txt and KDDTest+.txt here
│   ├── unsw_nb15/             # Place training and testing CSV files here
│   ├── cic_ids2017/           # Place weekday CSV files here
│   └── cic_iot2023/           # Place train.csv and test.csv here
│
├── outputs_rt_iot2022/
├── outputs_nsl_kdd/
├── outputs_unsw_nb15/
├── outputs_cic_ids2017/
└── outputs_cic_iot2023/
    ├── metrics_summary.json
    ├── ids_comparison.png
    └── feature_importance.png
```

---

## Pipeline Architecture

Each dataset script runs the same seven-stage pipeline:

```
Dataset Loading → Preprocessing → Label Preparation → Train/Test Split
       ↓
Rule-Based IDS ──────────────────────────────────────────┐
       ↓                                                  │
Decision Tree → Random Forest → Gradient Boosting         │
       ↓                                                  │
Evaluation (Accuracy, Precision, Recall, F1) ←───────────┘
       ↓
Output (metrics_summary.json, ids_comparison.png, feature_importance.png)
```

### Detection Approaches

**Rule-Based IDS (Baseline):** Hand-crafted threshold rules operating on interpretable traffic features such as packet counts, byte volumes, flow duration, and destination port. Represents the logic of traditional signature-based IDS tools (e.g. Snort, Suricata).

**ML Classifiers:**
- **Decision Tree** — single interpretable model; learned thresholds rather than manual rules
- **Random Forest** — ensemble of trees with parallel training (`n_jobs=-1`); also generates feature importance plots
- **Gradient Boosting** — sequential ensemble; focuses correction on previous misclassifications; strongest on complex/noisy datasets

---

## Datasets

Download each dataset from its official source and place in the corresponding `datasets/` subfolder.

| Dataset | Description | Source | Classes |
|---|---|---|---|
| **RT-IoT2022** | Real-time IoT traffic with labelled attack categories | [UCI ML Repository](https://archive.ics.uci.edu/dataset/942) | Normal, DoS, Recon, BruteForce (grouped) |
| **NSL-KDD** | Classic IDS benchmark, refined KDD Cup 99 | [UNB CIC](https://www.unb.ca/cic/datasets/nsl.html) | Normal, DoS, Recon, BruteForce (grouped) |
| **UNSW-NB15** | Modern enterprise traffic benchmark | [UNSW Canberra](https://research.unsw.edu.au/projects/unsw-nb15-dataset) | 10 official classes (retained as-is) |
| **CIC-IDS2017** | Realistic enterprise-style attacks across multiple days | [UNB CIC](https://www.unb.ca/cic/datasets/ids-2017.html) | Normal, BruteForce, DoS, DDoS, WebAttack, Botnet, PortScan, Infiltration, Heartbleed |
| **CICIoT2023** | Large-scale modern IoT benchmark with severe class imbalance | [UNB CIC](https://www.unb.ca/cic/datasets/ioт-dataset-2023.html) | Normal, DDoS, Recon, BruteForce (grouped) |

---

## Setup & Installation

```bash
# 1. Clone the repository
git clone https://github.com/jmilford14/Traditional-vs-ML-IDS.git
cd Traditional-vs-ML-IDS

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Requirements

- Python 3.9+
- pandas, numpy
- scikit-learn
- matplotlib, seaborn

No GPU required. All experiments were run on a standard laptop (Apple M2, 32 GB RAM) using CPU only.

---

## Usage

Run each dataset experiment independently. Each script expects its dataset files in the corresponding `datasets/` subfolder (see [Project Structure](#project-structure) above).

```bash
# RT-IoT2022
python ids_comparison.py

# NSL-KDD
python ids_nsl_kdd.py

# UNSW-NB15
python ids_unsw_nb15.py

# CIC-IDS2017
python ids_cic_ids2017.py

# CICIoT2023
python ids_cic_iot2023.py
```

Each script will print a live summary to the console and save three output files to the corresponding `outputs_*/` folder:

- `metrics_summary.json` — accuracy, precision, recall, F1 and per-class F1 for all models
- `ids_comparison.png` — multi-panel figure: bar charts, confusion matrices, per-class F1, radar plot
- `feature_importance.png` — top 15 Random Forest feature importances (mean decrease in impurity)

---

## Evaluation Metrics

Weighted F1-score is the primary metric due to class imbalance across all datasets. Additional metrics reported per model:

| Metric | Purpose |
|---|---|
| **Weighted F1** | Primary metric; balances precision and recall across all classes |
| **Accuracy** | Overall correct predictions |
| **Precision** | Rate of correct attack predictions (false alarm sensitivity) |
| **Recall** | Rate of detected actual attacks (missed detection sensitivity) |
| **Per-class F1** | Identifies weak detection on minority/rare attack classes |
| **Confusion Matrix** | Visualises misclassification patterns per class |

---

## Notable Findings

- **ML universally outperforms rule-based detection** across all five datasets, with the performance gap widening as dataset complexity increases
- **Ensemble methods are most robust** on complex/imbalanced datasets (UNSW-NB15, CICIoT2023); Decision Tree unexpectedly outperforms ensembles on NSL-KDD due to its simpler structure
- **No single classifier dominates universally** — dataset characteristics are as determinative as model architecture
- **Minority attack classes remain consistently hard to detect**, even for strong ensemble models (e.g. BruteForce in CICIoT2023, Worms/Backdoor in UNSW-NB15)
- **Near-perfect scores on RT-IoT2022 do not imply deployment readiness** — UNSW-NB15 performance (~0.73–0.75 F1) is a more realistic indicator

---

## Limitations

- Rule-based baseline is a simplified heuristic, not a full production IDS (e.g. Snort/Suricata)
- Offline evaluation only — not tested on live or streaming traffic
- Supervised learning requires labelled data, which may be unavailable in real deployments
- Excludes deep learning approaches (RNN, CNN, Transformer) and unsupervised anomaly detection
- Hyperparameters were not exhaustively tuned due to computational constraints

---

## Team

Developed as part of Computing Science Studio 2 (41079), UTS, Semester 1 2025.

| Name | Student ID |
|---|---|
| Mursal Niazy | 25347321 |
| Mehtaz Hasan | 24561944 |
| Petar Damnjanovic Yanase | 25461359 |
| Muhammedh Amri Zuhair | 14572580 |
| Pelise Milford | 24660767 |

---

## References

Key datasets and frameworks used in this project:

- S., B. & Nagapadma, R. (2023). RT-IoT2022. UCI Machine Learning Repository. https://doi.org/10.24432/C5P338
- Tavallaee, M. et al. (2009). NSL-KDD dataset. University of New Brunswick.
- Moustafa, N. & Slay, J. (2015). UNSW-NB15. UNSW Canberra Cyber.
- Sharafaldin, I. et al. (2018). CIC-IDS2017. Canadian Institute for Cybersecurity.
- Pinto, C. et al. (2023). CICIoT2023. Sensors, 23(13), 5941.

Full reference list available in the associated research paper.
