[README_IoT_IDS.md](https://github.com/user-attachments/files/35510085/README_IoT_IDS.md)
# Resilient Privacy-Preserving Hybrid IDS for Smart-City IoT

**Resilient Privacy-Preserving Hybrid Intrusion Detection Framework for Smart City IoT Networks Facing Adversarial Threats**

Official code for the paper submitted to *Information Technology and Control (ITC)*.

> Sheikh Abdul Wahab†, Ayesha Saadia\*, Noshina Tariq†, Muhammad Rizwan Rashid Rana†
> † Equal contribution · \* Corresponding author: ayeshasaadia23@gmail.com

---

## Overview

Smart-city intrusion detectors must be accurate, learn without pooling raw traffic, and stay useful when an adversary perturbs inputs or tampers with model updates. This framework combines:

- **Hybrid detector:** a CNN-BiLSTM-Attention network soft-voted with gradient-boosted trees (weights chosen on the validation set).
- **Federated learning:** FedProx over **20 / 100 / 400** non-IID clients (Dirichlet α = 0.5, 20% participation per round).
- **BC-Audit ledger:** a lightweight, permissioned, hash-chained ledger. Every client update is **SHA-256 hashed**, **Ed25519 signed**, given a suspicion score (1 − cosine to the coordinate-wise median update) and a reputation, then accepted or rejected (MAD outlier rule, κ = 3).
- **Federated adversarial training (FL-AT):** 50% clean + 50% PGD-5 local training.
- **Zero-day detection** (leave-one-family-out, softmax confidence), **continual federated update**, and **int8 edge deployment**.

Leakage-free evaluation: the data are **de-duplicated before splitting**, and models are also tested on a second, **naturally distributed** test set.

## Key Results

| Setting | Result |
|---|---|
| Balanced test set (hybrid ensemble) | **92.58% accuracy**, macro-F1 **0.906** |
| Natural-distribution test set (459,436 flows) | **99.57% accuracy** |
| Federated adversarial training | PGD accuracy **+8.5 to +18.6 pts**, at a clean-accuracy cost of 2.3 to 8.4 pts |

## Dataset

**CICIoT2023**, full release: 169 CSV files, 46.7 M flows, 7 traffic families (DoS/DDoS, Botnet/Mirai, Reconnaissance, Spoofing, Web-Based, Brute Force, Benign).
Preprocessing: median imputation + 1,000-quantile transform to [0, 1]; capped at 60,000 rows per class.

## Repository Structure

```
├── CMES_IoT_IDS_v4_2_FLfix.ipynb       # v4.2: multi-seed experiments + novelty modules
├── paper/ITC_Manuscript.docx           # Manuscript
└── README.md
```

> **Note:** v4 reuses the **v3 data cache and fixed train/val/test split** (stored in `CMES_IoT_IDS_v3_full/` on Google Drive, checked by signature). Run the v3 pipeline first.

## Quick Start (Google Colab)

1. Run the v3 notebook first so `/content/drive/MyDrive/CMES_IoT_IDS_v3_full` exists.
2. Open `CMES_IoT_IDS_v4_2_FLfix.ipynb` in Colab with a **T4 GPU**.
3. In the **CONFIG** cell, choose a profile:
   - `PROFILE = 'quick'`: seed 42 only, about 2 GPU hours
   - `PROFILE = 'full'`: seeds 42–46 + poisoning grid (many GPU hours, run over several sessions)
4. `Runtime → Run all`.

Runs are **resumable** (`RESUME = True`): every finished experiment is saved straight away. After a disconnect, just run all again.

## Experiments

| Part | What | Grid |
|---|---|---|
| **A** | Centralized models: LR, RF, XGB, LGBM, CNN, BiLSTM, Hybrid, Proposed ensemble | 5 seeds |
| **B** | Federated FedProx hybrid, Dirichlet non-IID, 50 rounds | 3 client counts × 5 seeds |
| **C** | Centralized adversarial robustness (FGSM / PGD, ε ∈ {0.01, 0.02, 0.05, 0.10}) | 5 seeds |
| **M1a** | Federated adversarial training (fine-tunes each Part-B model, 10 rounds) | 3 client counts × 5 seeds |
| **M1b** | 20% poisoning clients (label flip / sign flip −5×) vs FedAvg / Median / Trimmed mean / **BC-Audit** | 3 client counts × seeds 42–44 |
| **M2** | Audit ledger: tamper test + overhead vs number of clients | 20 / 100 / 400 clients |
| **M3** | Zero-day (leave-one-family-out) + continual federated update with a new attack | 5 seeds |
| **M4** | Edge cost: model size, 1-core CPU latency, int8 dynamic quantization | — |

All summaries report **mean ± std, 95% CI**, and paired tests across seeds (t-test, Wilcoxon, Holm correction).

## Key Hyper-parameters

| Parameter | Value |
|---|---|
| FL rounds / local epochs | 50 / 2 |
| FedProx μ | 0.01 |
| Client fraction per round | 0.20 (min 10 clients) |
| Dirichlet α | 0.5 |
| Adversarial ε / PGD steps | 0.05 / 10 |
| Seeds | 42, 43, 44, 45, 46 |

## Outputs

All results go to Google Drive under `CMES_IoT_IDS_v3_full/results_v4/`. The `*_summary.csv` files are the paper tables; also saved are `*_stats*.csv` files, predictions and trained models.

## Requirements

Python 3.10+, PyTorch, scikit-learn, XGBoost, LightGBM, pandas, numpy, scipy, matplotlib, cryptography (Ed25519; falls back to HMAC-SHA256 if missing).

## Citation

```bibtex
@article{wahab2026resilientids,
  title   = {Resilient Privacy-Preserving Hybrid Intrusion Detection Framework for
             Smart City IoT Networks Facing Adversarial Threats},
  author  = {Wahab, Sheikh Abdul and Saadia, Ayesha and Tariq, Noshina and Rana, Muhammad Rizwan Rashid},
  year    = {2026}
}
```

## Contact

Ayesha Saadia: ayeshasaadia23@gmail.com
