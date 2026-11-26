# Intelligent Network Intrusion Detection System (INIDS)

## Author & Repository Maintainer
**C Phani Bhushan Reddy**  
GitHub: [Phani424302](https://github.com/Phani424302)  
Email (Personal): [phani424302@gmail.com](mailto:phani424302@gmail.com)  
Email (College): [phanibhushan.22mic7270@vitap.ac.in](mailto:phanibhushan.22mic7270@vitap.ac.in)

## Published Research Paper & Co-Authors
This repository contains the implementation for our published IEEE group research paper:

- **Title:** Intelligent Network Intrusion Detection Using ML With Hybrid XGBoost and Anomaly Fusion
- **Venue:** 2025 2nd International Conference on Intelligent Systems for Cybersecurity (ISCS), IEEE
- **DOI:** [10.1109/ISCS69371.2025.11386234](https://doi.org/10.1109/ISCS69371.2025.11386234)
- **Authors (Dept. of SCOPE, VIT-AP University, Amaravathi, AP, India):**
  - Sampath Magapu
  - Praneeth Chindiri
  - **C Phani Bhushan Reddy**
  - V Venkata kalyan
  - M.S.S Lakshman Reddy
  - Siddique Ibrahim Peer Mohamed

## Overview
INIDS is a leakage-aware, tunable hybrid network intrusion detection system developed on the official UNSW-NB15 benchmark split. It combines a supervised XGBoost backbone (with `scale_pos_weight` imbalance handling) and an unsupervised benign-only anomaly detection ensemble composed of PCA reconstruction error and Isolation Forest outlier scores. The system fuses both signals via a convex risk score $r = \alpha\,p_{\text{sup}} + (1 - \alpha)\,s_{\text{anom}}$ and provides explicit operating-point control via fusion weight $\alpha$ and decision threshold $\tau$ without retraining.

## Features
- Leakage prevention by removing post hoc label proxy features (`attack_cat`) during ETL and strictly adhering to official train/test splits.
- Supervised learning using XGBoost with class imbalance handling (`scale_pos_weight`).
- Anomaly detection using PCA reconstruction errors (fit on benign samples) and Isolation Forest outlier scores.
- Tunable convex fusion with two interpretable parameters: fusion weight ($\alpha$) and alert threshold ($\tau$).
- Comprehensive evaluation metrics: Accuracy, Precision, Recall, F1-score, ROC-AUC, and PR-AUC.
- Operational analytics with hourly attack-rate curves, mini-batch alerting, and OLAP-style multidimensional rollups.
- Automated HTML/PDF reporting of detection results and analytics.
- Reproducible pipeline with saved model checkpoints (`nids_artifacts/`).

## Dataset
This project uses the public UNSW-NB15 dataset for network intrusion detection research:  
[https://research.unsw.edu.au/projects/unsw-nb15-dataset](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

Download the official training and testing CSV files and configure their paths in `INIDS.ipynb` before running the notebook.

## Installation
```bash
git clone https://github.com/Phani424302/Intelligent-Network-Intrusion-Detection-System.git
cd Intelligent-Network-Intrusion-Detection-System
pip install -r requirements.txt
```

## Usage
1. Download the UNSW-NB15 official train/test CSV files and set `TRAIN_CSV` / `TEST_CSV` in `INIDS.ipynb`.
2. Run `INIDS.ipynb` for preprocessing, training, fusion tuning, evaluation, and interactive HTML/PDF report generation.
3. Saved model artifacts and fusion parameters are exported to `nids_artifacts/`.

## Requirements
- Python 3.8+
- `numpy`, `pandas`, `scikit-learn`
- `xgboost`, `lightgbm`
- `matplotlib`, `seaborn`
- `joblib`, `ipywidgets`, `jupyter`
- `pdfkit`, `reportlab` (and optionally `weasyprint` for PDF export)

## Citation
If you use this work, please cite our IEEE ISCS 2025 paper:

```bibtex
@inproceedings{magapu2025inids,
  author    = {Magapu, Sampath and Chindiri, Praneeth and Reddy, C Phani Bhushan and Kalyan, V Venkata and Reddy, M.S.S Lakshman and Mohamed, Siddique Ibrahim Peer},
  title     = {Intelligent Network Intrusion Detection Using ML With Hybrid XGBoost and Anomaly Fusion},
  booktitle = {2025 2nd International Conference on Intelligent Systems for Cybersecurity (ISCS)},
  year      = {2025},
  doi       = {10.1109/ISCS69371.2025.11386234}
}
```

## References
- N. Moustafa and J. Slay, "UNSW-NB15: A comprehensive data set for network intrusion detection systems," MilCIS, 2015.
- T. Chen and C. Guestrin, "XGBoost: A scalable tree boosting system," KDD, 2016.
- I. T. Jolliffe, *Principal Component Analysis*, 2nd ed., Springer, 2002.
- F. T. Liu, K. M. Ting, and Z.-H. Zhou, "Isolation Forest," ICDM, 2008.

## License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Contact
For questions or collaboration, contact **C Phani Bhushan Reddy** at [phani424302@gmail.com](mailto:phani424302@gmail.com) or [phanibhushan.22mic7270@vitap.ac.in](mailto:phanibhushan.22mic7270@vitap.ac.in).
