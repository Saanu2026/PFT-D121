**PFT-D121: Progressive Fine-Tuning of DenseNet-121 on a CPU for Breast Cancer Histopathology**

***Overview***

Deep models for breast cancer histopathology are usually fine-tuned on GPUs and evaluated with image-level splits, which lets images of the same patient appear in both training and test sets. PFT-D121 is a CPU-feasible framework for BreakHis that is evaluated under a strictly patient-disjoint protocol. Every data-dependent step is fitted on the training patients of each fold only.

***Pipeline***

***BPDFHE*** brightness-preserving contrast enhancement (cached offline).

***Per-fold U-Net*** tissue mask, trained on stain-derived (H&E deconvolution) pseudo-masks.

***Masked texture features*** gated stain-aware GLCM and run-length features (156 per image) on the grey, hematoxylin and eosin channels.

***Progressive fine-tuning of DenseNet-121*** (ImageNet weights) with progressive unfreezing, layer-wise learning-rate decay, cached frozen-block inputs, bfloat16 autocast, gradient accumulation and activation checkpointing. Trains on 2 CPU cores.

***Texture fusion*** with the pooled DenseNet features.

***SPC head pruning*** (Scaled Policy Constraints, formulated as advantage-weighted knowledge distillation).

***MF-DLO*** a multi-fidelity Draco Lizard Optimizer with a patient-level fitness that configures each fold.

***Main results***

BreakHis, 37-patient subset (3,881 images), five patient-disjoint folds, two seeds (10 runs).

Metric	PFT-D121

Image-level accuracy	78.43 ± 4.66 %

Image-level balanced accuracy	78.99 ± 4.67 %

AUC	0.874 ± 0.040

Patient-level accuracy (threshold 0.5)	82.6 %

Patient-level accuracy (threshold chosen on inner folds)	87.0 %
