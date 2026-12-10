<div align="center">

# Brain Tumour MRI Classification: Leakage-Aware, Calibrated and Explainable EfficientNet-B0

[![Live demo](https://img.shields.io/badge/live_demo-NEURO%2F%2FSCAN-E8B04A?logo=githubpages&logoColor=black)](https://nishthaakalia.github.io/brain-tumor-mri-classification/)
[![Portfolio website](https://img.shields.io/badge/Portfolio-nishthaakalia.github.io-E8B04A&logo=googlechrome&logoColor=0F1B3D)](https://nishthaakalia.github.io/)
[![White paper](https://img.shields.io/badge/white_paper-PDF-1F3A8A)](v2/paper/brain_tumor_mri_white_paper.pdf)
[![Documentation](https://img.shields.io/badge/docs-documentation%2F-0F1B3D)](documentation/README.md)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-CPU-EE4C2C?logo=pytorch&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

**[Live demo: NEURO//SCAN](https://nishthaakalia.github.io/brain-tumor-mri-classification/)** · **[White paper (PDF)](v2/paper/brain_tumor_mri_white_paper.pdf)** ·
**[Documentation](documentation/README.md)**

</div>

> ⚠️ Research and education project, **not a medical device**. Do not use it for diagnosis or treatment decisions.

> **Capstone project** of the **Joint Certificate Programme in AI & ML (IIT Ropar × NIELIT Ropar)**.

Four-way classification of brain MRI slices (glioma, meningioma, pituitary tumour, no tumour) on the Kaggle
[Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), with evaluation
hygiene first: a perceptual-hash audit of near-duplicates shared by the official Training and Testing folders, a
leakage-aware split, an EfficientNet-B0 fine-tuned on a CPU, temperature scaling with an "uncertain" flag, six
sanity-checked explanation methods, and an in-browser demo.

By **Nishtha Kalia**, BCA, Department of Computer Science and Applications,
Mehr Chand Mahajan DAV College for Women, Panjab University, Chandigarh, India.
Email: [nishtha.kalia.2411@gmail.com](mailto:nishtha.kalia.2411@gmail.com) · ORCID: [0009-0006-7522-1221](https://orcid.org/0009-0006-7522-1221)

<p align="center"><img src="docs/screenshot.png" alt="NEURO//SCAN web demo: MRI viewer with a Grad-CAM overlay, class probabilities and the Why this prediction panel" width="100%"></p>

## Versions
| Version | Folder | Status | Test accuracy (95% CI) | Macro-F1 |
|---|---|---|---|---|
| **v2** | [`v2/`](v2/README.md) | current; served by the [live demo](https://nishthaakalia.github.io/brain-tumor-mri-classification/) | 91.9% (90.5%–93.2%) | 0.919 |
| v1 | [`v1/`](v1/README.md) | frozen; code runs at tag [`v1.0`](https://github.com/nishthaakalia/brain-tumor-mri-classification/tree/v1.0) | 93.4% (92.1%–94.5%) | 0.933 |

Both on the official Testing folder (n = 1,600). v2 uses a stricter duplicate rule and removes
1,223 instead of 1,198 Training images; it is
preferred because its split is cleaner, not because of its score. The difference in accuracy mainly reflects training
variance of a single seed ([v1 vs v2](documentation/changelog.md)). An identical model trained on the original folders
scores 96.1%; much of that gap appears to come from near-copies of Testing images in its training data.

## Notebooks (v2, Google Colab)
| # | Notebook | Colab |
|---|---|---|
| 1 | [`01_data_and_deduplication.ipynb`](v2/notebooks/01_data_and_deduplication.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nishthaakalia/brain-tumor-mri-classification/blob/main/v2/notebooks/01_data_and_deduplication.ipynb) |
| 2 | [`02_training_efficientnet_b0.ipynb`](v2/notebooks/02_training_efficientnet_b0.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nishthaakalia/brain-tumor-mri-classification/blob/main/v2/notebooks/02_training_efficientnet_b0.ipynb) |
| 3 | [`03_evaluation_and_calibration.ipynb`](v2/notebooks/03_evaluation_and_calibration.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nishthaakalia/brain-tumor-mri-classification/blob/main/v2/notebooks/03_evaluation_and_calibration.ipynb) |
| 4 | [`04_explainable_ai.ipynb`](v2/notebooks/04_explainable_ai.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nishthaakalia/brain-tumor-mri-classification/blob/main/v2/notebooks/04_explainable_ai.ipynb) |
| 5 | [`05_onnx_export_and_web_demo.ipynb`](v2/notebooks/05_onnx_export_and_web_demo.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nishthaakalia/brain-tumor-mri-classification/blob/main/v2/notebooks/05_onnx_export_and_web_demo.ipynb) |

Quick start (local): `git clone https://github.com/nishthaakalia/brain-tumor-mri-classification.git && cd brain-tumor-mri-classification/v2 && pip install -r requirements.txt`,
then follow the [reproducibility guide](REPRODUCIBILITY.md).

## Documentation
The full documentation is in [`documentation/`](documentation/README.md):

1. [Overview and quick start](documentation/overview.md)
2. [Dataset and data card](documentation/data_card.md)
3. [Duplicate audit and leakage-aware split](documentation/dedup_and_splits.md)
4. [Model and training](documentation/model_and_training.md)
5. [Evaluation and calibration](documentation/evaluation_and_calibration.md)
6. [Explainability](documentation/explainability.md)
7. [Web demo and ONNX export](documentation/web_demo.md)
8. [v1 vs v2 and changelog](documentation/changelog.md)
9. [Reproducibility guide](REPRODUCIBILITY.md)
10. [Repository structure](documentation/repository_structure.md)
11. [Script and API reference](documentation/scripts_reference.md)
12. [Results catalogue](documentation/results_catalogue.md)
13. [Model card](documentation/model_card.md)
14. [Limitations](documentation/limitations.md)
15. [Future work](documentation/future_work.md)
16. [References](documentation/references.md)
17. [FAQ and troubleshooting](documentation/faq.md)

Project files: [CONTRIBUTING](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [CITATION.cff](CITATION.cff) ·
[references.bib](references.bib) · [LICENSE](LICENSE)

## Repository layout
```text
v2/              current version: src/, scripts/, notebooks/, results/, models/, paper/, README, requirements
v1/              frozen first version (same layout; code runs at tag v1.0)
docs/            GitHub Pages web demo (serves the v2 model)
documentation/   long-form documentation
tests/           tests for the v2 code and the demo
```
Details: [repository structure](documentation/repository_structure.md).

## Limitations
One training seed and CPU training; no external or clinical validation; label noise and possible remaining near-duplicates
in the dataset; confidence intervals that exclude training variance; explanation methods that do not beat a random map on
the deletion test, with Integrated Gradients failing the randomisation sanity check. The preset-image recompression in the
demo was fixed in v2.0.2. Full list: [limitations](documentation/limitations.md).

## Future work
Several seeds, an external test set, patient-level data, stronger duplicate detection, relabelling of conflicting groups,
better uncertainty and out-of-distribution checks, and tumour masks to test explanation localisation:
[future work](documentation/future_work.md).

## Preprint
[Memorised, Not Diagnosed? Auditing Near-duplicate Leakage, Calibration and Explanation Faithfulness in Brain Tumour MRI Classification](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7736020). *[SSRN preprint](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7736020)*, 2026.

## References
The white paper's 28 references with DOIs/URLs, plus dataset and software citations, are in
[references](documentation/references.md) and [`references.bib`](references.bib). To cite this project, use
[`CITATION.cff`](CITATION.cff).

## License
[MIT](LICENSE) © 2026 Nishtha Kalia. Dataset © its Kaggle author and source collections (CC BY 4.0); EfficientNet-B0
weights from timm (Apache-2.0); ONNX Runtime Web by Microsoft (MIT); Captum (BSD-3-Clause).

## Other repositories by Nishtha Kalia

| Repository | Description | Live |
|---|---|---|
| [nishthaakalia](https://github.com/nishthaakalia/nishthaakalia) | My GitHub profile: Computer Vision & medical imaging AI portfolio, projects, publications and preprints | [profile](https://github.com/nishthaakalia) |
| [nishthaakalia.github.io](https://github.com/nishthaakalia/nishthaakalia.github.io) | Portfolio website: Computer Vision & Deep Learning Engineer (Medical Imaging AI), projects, research and publications | [Open](https://nishthaakalia.github.io/) |
| [brain-tumor-mri-classification](https://github.com/nishthaakalia/brain-tumor-mri-classification) | Brain tumour MRI classification (glioma, meningioma, pituitary, no tumour): near-duplicate leakage audit, calibrated EfficientNet-B0, 6 sanity-checked XAI methods, in-browser ONNX demo | [Open](https://nishthaakalia.github.io/brain-tumor-mri-classification/) |
| [beed-ml-study](https://github.com/nishthaakalia/beed-ml-study) | Bangalore EEG Epilepsy Dataset (BEED): provenance audit, temporal-leakage analysis and leakage-aware benchmark of seizure-type classifiers, with an interactive results explorer | [Open](https://nishthaakalia.github.io/beed-ml-study/) |
| [pan-cancer-classification](https://github.com/nishthaakalia/pan-cancer-classification) | Pan-cancer tumour-type classification on UCI TCGA RNA-Seq: leakage, equivalence, calibration, conformal reliability and data efficiency, with an interactive results explorer | [Open](https://nishthaakalia.github.io/pan-cancer-classification/) |
| [potato-leaf-disease-yolo11](https://github.com/nishthaakalia/potato-leaf-disease-yolo11) | Potato leaf disease classification (early blight, late blight, healthy) with YOLO11n-cls on PlantVillage: leakage-checked group split, 99.69% held-out test top-1, Grad-CAM explanations and an interactive explorer | [Open](https://nishthaakalia.github.io/potato-leaf-disease-yolo11/) |
| [responsible-ai-uci-adult](https://github.com/nishthaakalia/responsible-ai-uci-adult) | Responsible AI audit on UCI Adult: fairness with bootstrap CIs, SHAP/LIME/permutation explanation audit, governance crosswalk | — |
| [Agentic-Engineering-Ebook](https://github.com/nishthaakalia/Agentic-Engineering-Ebook) | *Agentic Engineering*: a practical notebook-book on building secure, human-centred multi-tenant SaaS with AI coding agents (my role: contributor) | — |
