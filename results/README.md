# Released Benchmark Results & PR Curves

This directory provides the precomputed quantitative summaries and exact 99-threshold Precision-Recall (PR) curves reported in **BiCrisp: Bilateral Semantic-Geometric Fusion and Bipartite Label Alignment for Crisp Edge Detection**.

## Evaluation Protocols

- **CEval (Crisp Evaluation, Raw):** Evaluates single-forward continuous edge probability maps directly without non-maximum suppression (HNMS) and without morphological thinning (`thin = 0` in official MATLAB evaluation).
- **SEval (Standard Evaluation, Thinned):** Evaluates the same probability maps after standard Hessian NMS and morphological thinning.
- **Matching Tolerances:** `maxDist = 0.0075` on the BSDS500 test set (200 images) and `maxDist = 0.011` on the NYUDv2-RGB test set (654 images, RGB only).

## Contents

| Path | Description |
| :--- | :--- |
| `benchmark_summary.json` | Structured JSON containing BSDS500 test, NYUDv2-RGB (in-domain & zero-shot), BSDS500 validation physical crispness diagnostics, and V100S efficiency metrics. |
| `matlab_ceval_parity.csv` | Official MATLAB CEval (no thinning) vs. Python CEval parity audit across all eight test-set models (Table 5a of the manuscript). |
| `bsds500_test/*.json` | 99-threshold PR curves on the BSDS500 test set for `BiCrisp` (Seed 1, Seed 2, 2-seed mean CEval & SEval), `SAM3-JointRes` (CEval & SEval), `SAM3-Dense` (CEval), and `SAM2-Dense` (2-seed mean CEval). |
| `nyudv2_rgb_test/*.json` | 99-threshold PR curves on the NYUDv2-RGB test set for `BiCrisp` in-domain (Seed 1, Seed 2, 2-seed mean), `BiCrisp-FT`, `BiCrisp` zero-shot (Seed 1, Seed 2, 2-seed mean), `SAM3-Dense` in-domain (CEval & SEval), and `SAM2-Dense` zero-shot. |

## PR Curve JSON Schema

Each file under `bsds500_test/` and `nyudv2_rgb_test/` follows a uniform schema:

```json
{
  "benchmark": "BSDS500 test set (200 images)",
  "maxDist": 0.0075,
  "model": "BiCrisp (Ours, 2-seed mean)",
  "protocol": "CEval (raw, no NMS / no thinning)",
  "num_thresholds": 99,
  "curve_peak_f1": 0.879185,
  "curve_peak_threshold": 0.56,
  "notes": "...",
  "points": [
    { "threshold": 0.01, "recall": 0.99, "precision": 0.12, "f1": 0.21 }
  ]
}
```

> **Note on 2-seed means:** As reported in Tables 1, 2, and 5 of the paper, reported two-seed ODS values (e.g., `87.93%` on BSDS500 and `83.21%` on NYUDv2-RGB) are the exact arithmetic means of the two individual seeds' official MATLAB ODS scores (`(87.95 + 87.91) / 2 = 87.93%`; `(83.22 + 83.21) / 2 = 83.21%`). Individual seed PR curves are also included alongside each pointwise mean curve.
