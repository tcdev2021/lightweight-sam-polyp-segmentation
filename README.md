# Lightweight SAM Fine-Tuning for Colonoscopy Polyp Segmentation

## Overview

This project investigates the effectiveness of lightweight adaptation of the Segment Anything Model (SAM) for colonoscopy polyp segmentation. The approach employs a frozen pretrained SAM image encoder and a compact convolutional segmentation head to improve segmentation performance while limiting the number of trainable parameters.

A compact U-Net serves as the baseline for comparative evaluation on the Kvasir-SEG dataset.

This repository contains an AI-assisted reconstruction of the implementation associated with my IEEE BECITHCON 2025 publication.

## Methodology

- Pretrained SAM ViT-B image encoder with frozen weights.
- Lightweight convolutional segmentation head.
- Compact U-Net baseline.
- Binary cross-entropy loss and AdamW optimization.
- Mixed-precision training.
- Cached image embeddings for efficient training.
- Evaluation using Dice coefficient and Intersection over Union (IoU).

## Dataset

The experiments use Kvasir-SEG, a publicly available dataset containing 1,000 colonoscopy images with corresponding segmentation masks.

| Dataset split | Samples |
|---|---:|
| Training | 700 |
| Validation | 150 |
| Testing | 150 |

All images and masks are resized to 352 × 352 pixels.

Dataset: https://datasets.simula.no/kvasir-seg/

## Experimental Configuration

| Parameter | U-Net | Lightweight SAM |
|---|---:|---:|
| Training epochs | 30 | 20 |
| Batch size | 8 | 8 |
| Learning rate | 0.0005 | 0.0005 |
| Optimizer | AdamW | AdamW |
| Loss function | BCE | BCE |
| Encoder | Trainable | Frozen |

## Published Results

The following results were reported in the original publication.

| Model | Trainable Parameters | Dice | IoU |
|---|---:|---:|---:|
| U-Net | 162K | 0.53 | 0.41 |
| Lightweight SAM | 166K | 0.71 | 0.56 |

Results obtained from the reconstructed implementation are stored separately in the `results` directory.

## Implementation

The complete experimental pipeline is available in `lightweight_sam_polyp_segmentation.ipynb`.

The notebook includes dataset preparation, model implementation, feature extraction, training, validation, quantitative evaluation and qualitative segmentation comparisons.

## Getting Started

Open the notebook in Google Colab, enable a GPU runtime and execute the cells sequentially. Dataset acquisition and pretrained model initialization are included in the notebook.

## Reproducibility and Limitations

The original implementation is unavailable. Therefore, certain experimental details, including the SAM backbone variant, network channel configurations and dataset split indices, have been reconstructed.

The current implementation uses fixed cached embeddings without random image-level augmentation during training. Consequently, reconstructed results may differ from those reported in the publication.

The evaluation is limited to a single dataset, and the lightweight design refers to the number of trainable parameters rather than the total model size.

## Technologies

Python, PyTorch, Segment Anything, NumPy, Pandas, Matplotlib and Google Colab.

## Publication

Tapas Chandra Dev, “Lightweight SAM Fine-Tuning for Colonoscopy Polyp Segmentation,” IEEE BECITHCON, 2025.

DOI: https://doi.org/10.1109/BECITHCON69222.2025.11504254

## Author

Tapas Chandra Dev

Research interests: Medical Image Analysis, Computer Vision, Deep Learning and Medical Image Segmentation.