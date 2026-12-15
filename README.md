#PFT-D121: Progressive Fine-Tuning of DenseNet-121 on a CPU for Breast Cancer Histopathology#

Official code for the article "PFT-D121: Progressive Fine-Tuning of DenseNet-121 on a CPU for Breast Cancer Histopathology Classification under a Patient-Disjoint Protocol".

Authors: Vindhya P. Malagi, Sahana Lokesh R., Reshma S. Dayananda Sagar College of Engineering, Bengaluru, and Ramaiah Institute of Technology, Bengaluru, India.

Open In Colab

Overview

Deep models for breast cancer histopathology are usually fine-tuned on GPUs and evaluated with image-level splits, which lets images of the same patient appear in both training and test sets. PFT-D121 is a CPU-feasible framework for BreakHis that is evaluated under a strictly patient-disjoint protocol. Every data-dependent step is fitted on the training patients of each fold only.

Pipeline

BPDFHE brightness-preserving contrast enhancement (cached offline).
Per-fold U-Net tissue mask, trained on stain-derived (H&E deconvolution) pseudo-masks.
Masked texture features: gated stain-aware GLCM and run-length features (156 per image) on the grey, hematoxylin and eosin channels.
Progressive fine-tuning of DenseNet-121 (ImageNet weights) with progressive unfreezing, layer-wise learning-rate decay, cached frozen-block inputs, bfloat16 autocast, gradient accumulation and activation checkpointing. Trains on 2 CPU cores.
Texture fusion with the pooled DenseNet features.
SPC head pruning (Scaled Policy Constraints, formulated as advantage-weighted knowledge distillation).
MF-DLO: a multi-fidelity Draco Lizard Optimizer with a patient-level fitness that configures each fold.
Main results

BreakHis, 37-patient subset (3,881 images), five patient-disjoint folds, two seeds (10 runs).

Metric	PFT-D121
Image-level accuracy	78.43 ± 4.66 %
Image-level balanced accuracy	78.99 ± 4.67 %
AUC	0.874 ± 0.040
Patient-level accuracy (threshold 0.5)	82.6 %
Patient-level accuracy (threshold chosen on inner folds)	87.0 %

Findings from the article:

PFT-D121 had the highest mean accuracy and AUC among the compared methods. After Holm correction it was significantly better only than four texture-based or classical baselines, and not significantly different from any CNN-based method.
SPC pruning was equivalent to the unpruned model within ±2 points.
Texture fusion, BPDFHE and MF-DLO changed accuracy by less than one point, without demonstrated equivalence.
CBAM attention lowered accuracy by 5.83 points and destabilized training.

See the paper for full tables, statistical tests and limitations (37 of 82 patients, single center, overlapping test patients across folds).
