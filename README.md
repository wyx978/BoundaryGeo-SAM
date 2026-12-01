# BoundaryGeo-SAM

Official repository for the paper:

> **BoundaryGeo-SAM: SAM-based cell segmentation via boundary-gated injection and geometric loss with Gaussian adaptive weighting**  
> Herong Zheng, Yuxuan Wang, and Xiang Pan*  
> *College of Computer Science and Technology, Zhejiang University of Technology*  
> Published in *Medical & Biological Engineering & Computing* — [DOI: 10.1007/s11517-026-03729-3](https://doi.org/10.1007/s11517-026-03729-3)

---

## Overview

**BoundaryGeo-SAM** is a prompt-free 2D cell instance segmentation framework built upon a SAM ViT-Large encoder and a Cellpose-SAM-style dense prediction head. It introduces two lightweight, complementary mechanisms:

1. **Boundary-Gated Feature Injection (BGFI)**: Uses predicted boundary logits from the Boundary Head to spatially gate aligned shallow ViT features ($k = \lfloor L/3 \rfloor$) before perturbative residual injection into the main dense decoding branch, operating at both training and inference time without requiring per-instance prompts.
2. **Geometric Loss with Gaussian Adaptive Weighting (GL-GAW)**: Couples boundary classification and normalized signed distance field (SDF) regression under spatially concentrated Gaussian weight maps and a progressive curriculum after semantic warm-up.

Across five independent random seeds (`42, 123, 456, 789, 2024`):
- **DeepCell (DynamicNuclearNet)**: Improves relative mean Dice (+4.1%) and IoU (+6.2%) over Cellpose-SAM, reaching mean AJI `0.951 ± 0.017` and Boundary IoU `0.818 ± 0.027`.
- **LIVECell**: Increases mean COCO-style mask AP from `0.556` to `0.588` and AP@0.75 from `0.593` to `0.639`.
- **Overhead**: Adds only `0.15M` parameters (~0.05%) with ~1% throughput difference while preserving prompt-free dense inference.

---

## Repository Structure

```text
BoundaryGeo-SAM/
├── boundarygeo_sam/        # Core model components
│   ├── models/             # ViT-L backbone wrapper, BGFI module, and multi-output heads
│   ├── losses/             # GL-GAW loss, SDF target builder, and progressive curriculum
│   └── utils/              # Flow integration, clustering, and evaluation metrics
├── configs/                # Training and evaluation configurations (DeepCell & LIVECell)
├── scripts/                # Training, evaluation, and profiling entrypoints
└── README.md
```

> **Status**: Core repository structure initialized; cleaned training/evaluation scripts and configuration files are being organized for release.

---

## Datasets

Experiments in the paper use publicly available 2D microscopy benchmarks only:
- **DeepCell (DynamicNuclearNet)**: Official train/val/test partitions across NIH-3T3, HeLa-S3, GOWT1, RAW 264.7, and PC-3.
- **LIVECell**: Official label-free phase-contrast instance segmentation splits across eight cell lines.
- **External Zero-Shot / Cross-Dataset Checks**: BlastoSPIM and PlantSeg (lateral root & ovules) 2D slices following the Cellpose-SAM evaluation protocol.

---

## Citation

```bibtex
@article{zheng2026boundarygeosam,
  title   = {BoundaryGeo-SAM: SAM-based cell segmentation via boundary-gated injection and geometric loss with Gaussian adaptive weighting},
  author  = {Zheng, Herong and Wang, Yuxuan and Pan, Xiang},
  journal = {Medical \& Biological Engineering \& Computing},
  year    = {2026},
  doi     = {10.1007/s11517-026-03729-3}
}
```

---

## Acknowledgements

This work was supported by the Major Program of the National Natural Science Foundation of China (Grant No. 22494713).
