<div align="center">

# BiCrisp: Bilateral Semantic-Geometric Fusion and Bipartite Label Alignment for Crisp Edge Detection

**Jiashu Xu**<sup>1</sup>, **Beibei Jing**<sup>1</sup>, **Xue Wang**<sup>2</sup>, **Zhimin Yuan**<sup>2</sup>, **Ning Cheng**<sup>1</sup>, **Yihua Lan**<sup>2,*</sup>

<sup>1</sup>School of Software Engineering, Nanyang Normal University, Nanyang 473061, Henan, China  
<sup>2</sup>School of Artificial Intelligence, Nanyang Normal University, Nanyang 473061, Henan, China  
<sup>*</sup>Corresponding author (`yihualan@nynu.edu.cn`)

[![Results](https://img.shields.io/badge/Public%20Results-PR%20Curves%20%26%20Tables-2E8B57.svg)](#released-results-and-usage)
[![Code](https://img.shields.io/badge/Code%20%26%20Weights-Coming%20Upon%20Acceptance-D97706.svg)](#release-roadmap)
[![License](https://img.shields.io/badge/License-MIT-64748B.svg)](LICENSE)

</div>

---

> **Release Notice:** This repository currently provides the **precomputed quantitative results, 99-threshold Precision-Recall curves, official MATLAB parity audit, and high-resolution visual comparisons** for **BiCrisp**. The full PyTorch training/inference codebase, configuration files, pretrained checkpoints, and full-dataset raw prediction maps will be publicly released here **upon acceptance of the manuscript**.

---

## Release Roadmap

- [x] Release official benchmark summary tables (`results/benchmark_summary.json`) and MATLAB parity audit (`results/matlab_ceval_parity.csv`)
- [x] Release 99-threshold Precision-Recall curves for BSDS500 and NYUDv2-RGB (`results/bsds500_test/`, `results/nyudv2_rgb_test/`)
- [x] Release high-resolution architecture, mechanism, PR-curve, qualitative, and ablation figures (`assets/`)
- [ ] Release full PyTorch training, inference, and evaluation source code *(upon paper acceptance)*
- [ ] Release pretrained checkpoints for BSDS500 and NYUDv2-RGB *(upon paper acceptance)*
- [ ] Release full test-set single-forward raw edge prediction archives *(upon paper acceptance)*

---

## Overview

<div align="center">
  <img src="assets/fig1_diagnostic_teaser.png" width="100%" alt="BiCrisp Diagnostic Teaser"/>
</div>

Vision foundation models have advanced semantic boundary recognition, yet deep edge detectors still predict blurred ribbons that depend on non-maximum suppression (HNMS) and morphological thinning for single-pixel contours. Under dense pixel supervision, scaling from SAM2 to frozen SAM3 ViT-H leaves raw BSDS500 accuracy stagnant (`86.10%` vs. `86.14%` ODS) and leaves secondary ghost-ring halos around `48.4%–57.0%` of isolated boundaries.

**BiCrisp** resolves this bottleneck through a three-level fusion framework that freezes `98.79%` of SAM3 ViT-H (`5.56M` trainable parameters, `1.21%`) and produces single-pixel crisp contours in **one deterministic RGB forward pass (`M = 1`)** without test-time augmentation, NMS, or thinning:

- **Level 1 — Cross-Granularity Semantic Fusion:** Adapts frozen SAM3 ViT-H via image-conditioned adapters (`B7, B15, B23`) and zero-initialized multi-granularity side-taps to produce a semantic boundary prior `(F_sem, P_sem)`.
- **Level 2 — Endpoint-Aligned Bilateral Semantic-Geometric Fusion:** Extracts native pixel-grid luminance derivatives (`1×` full-resolution path + `½×` endpoint-aligned symmetric path), gates them with high-level semantics (`F_loc ⊙ G`), and refines logits in FP32 (`z = logit(P_sem) + Δz`).
- **Level 3 — Bipartite Label Alignment & Saturation Control (Training Only):** Replaces fixed-grid averaging with mass-conserving 1-to-1 bipartite ridge matching aligned to the halo radius (`τ = r_h = 0.0075 D`), paired with dead-zone upper-logit regularization above `z_max` to prevent high-confidence saturation and ranking collapse.

<div align="center">
  <img src="assets/fig2_architecture.png" width="100%" alt="BiCrisp Three-Level Architecture"/>
</div>

<details>
<summary><b>Click to view Sampling-Grid Alignment &amp; Multi-Annotator Supervision Mechanism (Fig. 3)</b></summary>
<br/>
<div align="center">
  <img src="assets/fig3_mechanism.png" width="100%" alt="BiCrisp Grid Alignment and Supervision Mechanism"/>
</div>
</details>

---

## Main Benchmark Results

All metrics are reported in `%`. **CEval** evaluates raw predictions directly with **no NMS and no thinning**; **SEval** applies standard HNMS and morphological thinning. All BiCrisp results use a single deterministic RGB forward pass (`M = 1`, single scale, no depth cues).

### 1. BSDS500 Test Set (`maxDist = 0.0075`)

| Method | Venue | Setting | CEval ODS ↑ | CEval OIS ↑ | CEval AP ↑ | SEval ODS ↑ | SEval OIS ↑ | SEval AP ↑ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| EDTER | CVPR'22 | SS / MS+VOC | 69.8 | 70.6 | -- | 82.4 / 84.8 | 84.1 / 86.5 | 88.0 / 90.3 |
| UAED | CVPR'23 | SS / MS+VOC | 72.2 | 73.1 | -- | 82.9 / 84.4 | 84.7 / 86.4 | 89.2 / 90.5 |
| DiffusionEdge | AAAI'24 | SS (5-step) | 74.9 | 75.4 | -- | 83.4 | 84.8 | 81.5 |
| RankED | CVPR'24 | SS / MS+VOC | 63.1 | 63.7 | 68.6 | 82.4 / 84.4 | 84.0 / 86.0 | 89.5 / 91.6 |
| MuGE | CVPR'24 | SS (`M = 1/11`) | 72.0 / 74.5 | 72.8 / 75.2 | 80.0 / -- | 83.1 / 85.0 | 84.7 / 85.6 | 88.6 / 88.2 |
| SAUGE | AAAI'25 | SS (`M = 1/11`) | 70.0 / 70.6 | 71.4 / 71.5 | 76.8 / -- | 84.7 / 85.7 | 86.8 / 86.5 | 89.8 / 89.6 |
| DiffEdge + MatchED | CVPR'26 | SS | 83.3 | 84.8 | 89.5 | 83.3 | 84.8 | 88.5 |
| SAUGE + MatchED | CVPR'26 | SS | 85.4 | 87.0 | 91.2 | 84.6 | 86.4 | 89.1 |
| MEMO | CVPR'26 | SS, Syn.+Real (`M = 1/11`) | 83.6 / 85.5 | 84.1 / 86.0 | -- | 85.4 / 87.3 | 86.1 / 87.8 | -- |
| *SAM2-Dense (2-seed)* | *Controlled* | *SS (BSDS)* | 86.14 | 87.32 | 90.47 | 86.74 | 87.99 | 91.63 |
| *SAM3-Dense* | *Controlled* | *SS (BSDS)* | 86.10 | 87.33 | 92.01 | 86.63 | 88.22 | 93.69 |
| *SAM3-JointRes* | *Controlled* | *SS (BSDS)* | 86.32 | 87.49 | 91.72 | 87.22 | 88.61 | **94.08** |
| **BiCrisp (Ours, 2-seed)** | **Ours** | **SS (BSDS, `M = 1`)** | **87.93** | **89.30** | **93.23** | **87.31** | **88.94** | 93.70 |

> On BSDS500, raw BiCrisp surpasses its own HNMS+thinned output by **+0.61 pp ODS** (`87.93%` vs. `87.31%`).

### 2. NYUDv2-RGB Test Set (`maxDist = 0.011`, RGB Only)

| Method | Role / Venue | Regime | CEval ODS ↑ | CEval OIS ↑ | CEval AP ↑ | SEval ODS ↑ | SEval OIS ↑ | SEval AP ↑ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| EDTER | CVPR'22 | In-Domain (RGB) | 43.0 | 45.7 | -- | 77.4 | 78.9 | 79.7 |
| DiffusionEdge | AAAI'24 | In-Domain (RGB) | 73.2 | 73.8 | -- | 76.1 | 76.6 | -- |
| RankED | CVPR'24 | In-Domain (RGB) | 47.7 | 49.0 | 48.3 | 78.0 | 79.3 | 82.6 |
| DiffEdge + MatchED | CVPR'26 | In-Domain (RGB) | 75.9 | 76.2 | 70.3 | 75.8 | 76.2 | 70.3 |
| RankED + MatchED | CVPR'26 | In-Domain (RGB) | 77.5 | 78.4 | 80.6 | 77.4 | 78.4 | 80.2 |
| *SAM3-Dense* | *Same-Backbone* | *In-Domain (RGB, 8 ep)* | 53.83 | 55.07 | 54.24 | 82.53 | 83.79 | 87.44 |
| BiCrisp-FT (Ours) | BSDS → NYUD | Fine-Tune (RGB, 4 ep) | 82.82 | 83.94 | 87.65 | 82.73 | 83.96 | 87.78 |
| **BiCrisp (Ours, 2-seed)** | **Ours** | **In-Domain (RGB, 8 ep)** | **83.21** | **84.29** | **87.78** | **83.06** | **84.24** | **87.88** |
| SAUGE* | AAAI'25 | Zero-Shot (BSDS) | 49.1 | 51.7 | 55.4 | 75.8 | 78.2 | 81.0 |
| SAUGE + MatchED* | CVPR'26 | Zero-Shot (BSDS) | 75.8 | 77.9 | 81.3 | 76.0 | 78.4 | 81.1 |
| *SAM2-Dense (2-seed)*\* | *Controlled* | *Zero-Shot (BSDS)* | 72.45 | 73.95 | 77.62 | 73.86 | 75.37 | 79.06 |
| **BiCrisp (Zero-Shot, 2-seed)** | **Ours** | **Zero-Shot (BSDS)** | **77.08** | **78.89** | **83.03** | **77.17** | **79.15** | **83.65** |

> Under Kinect RGB-depth misregistration, same-backbone `SAM3-Dense` collapses to `53.83%` raw ODS (`-28.70 pp` vs. HNMS), whereas raw BiCrisp reaches **83.21% ODS** (`+0.15 pp` over its own thinning) and transfers zero-shot at **77.08% raw ODS** (`+4.63 pp` over zero-shot `SAM2-Dense`).

<div align="center">
  <img src="assets/fig4_pr_curves.png" width="100%" alt="Precision-Recall Curves on BSDS500 and NYUDv2-RGB"/>
</div>

### 3. Physical Diagnostics, Causal Ablation, and Efficiency

- **Single-pixel sharpness & ghost suppression (BSDS500 validation):** BiCrisp narrows active ridge width to **`1.040–1.048 px`**, zeroes horizontal drift (`±0.03 px`), cuts secondary ghost-ring peaks from `48.35%–87.93%` down to **`5.05%–5.73%`** (`8×` to `17×` reduction), and raises `4–6 px` close-contour resolution to **`36.43%–39.67%`**.
- **Official MATLAB parity:** Across all 8 audited test-set models, official MATLAB CEval (no thinning) matches our Python evaluator within `≤ 3.1 × 10⁻⁵` ODS and `≤ 0.5 × 10⁻⁵` AP (full log in [`results/matlab_ceval_parity.csv`](results/matlab_ceval_parity.csv)).
- **Modest overhead (single V100S 32 GB, `425 × 560` NYUDv2-RGB):** `459.47M` total / `5.56M` (`1.21%`) trainable parameters (`+0.71M` over `SAM3-Dense`), `2.39 GB` peak VRAM (`+15 MB`), `405.1 ms` single forward pass (`+6.8%`), requiring **zero post-processing**.

<div align="center">
  <img src="assets/fig8_ablation_mechanisms.png" width="100%" alt="Causal Ablation and Raw-over-Thinning Reversal"/>
</div>

---

## Qualitative Comparisons

<details open>
<summary><b>BSDS500 Test Set — Native Single-Forward Raw Outputs (Fig. 5)</b></summary>
<br/>
<div align="center">
  <img src="assets/fig5_qual_bsds.png" width="100%" alt="BSDS500 Qualitative Comparison"/>
</div>
</details>

<details>
<summary><b>NYUDv2-RGB Test Set — Zero-Shot and In-Domain Raw Outputs (Fig. 6)</b></summary>
<br/>
<div align="center">
  <img src="assets/fig6_qual_nyud.png" width="100%" alt="NYUDv2-RGB Qualitative Comparison"/>
</div>
</details>

<details>
<summary><b>BSDS500 Validation — 5–6 px Close-Contour Resolution &amp; Ghost-Halo Elimination (Fig. 7)</b></summary>
<br/>
<div align="center">
  <img src="assets/fig7_qual_close_contour.png" width="100%" alt="Close-Contour and Ghost-Halo Qualitative Comparison"/>
</div>
</details>

---

## Released Results and Usage

```text
BiCrisp/
├── README.md
├── LICENSE
├── assets/                          # Publication figures (Figs. 1–8)
└── results/
    ├── README.md                    # Data schema & evaluation protocol notes
    ├── benchmark_summary.json       # Structured Tables 1–5 metrics & efficiency
    ├── matlab_ceval_parity.csv      # Official MATLAB vs. Python CEval parity audit
    ├── bsds500_test/                # 99-threshold PR curves (BSDS500 test set)
    └── nyudv2_rgb_test/             # 99-threshold PR curves (NYUDv2-RGB test set)
```

Researchers comparing against **BiCrisp** can directly load our exact 99-threshold PR curves:

```python
import json

with open("results/bsds500_test/bicrisp_2seed_mean_ceval_pr.json") as f:
    curve = json.load(f)

recalls = [pt["recall"] for pt in curve["points"]]
precisions = [pt["precision"] for pt in curve["points"]]
print(f"{curve['model']} | peak curve F1: {curve['curve_peak_f1']*100:.2f}%")
```

See [`results/README.md`](results/README.md) for the complete file listing and JSON field descriptions.

---

## License & Contact

This repository is released under the [MIT License](LICENSE). For questions regarding the paper or released results, please open a GitHub issue or contact the corresponding author at `yihualan@nynu.edu.cn`.
