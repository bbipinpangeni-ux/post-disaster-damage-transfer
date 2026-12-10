
# Building Damage Classification with CLIP and Claude

### Few-Shot Transfer from Hurricane Harvey to Hurricane Dorian

**AI for Mobility | University of South Florida | Fall 2026**

---

## 1. Project Overview

This project investigates AI-assisted post-disaster building damage classification using Contrastive Language-Image Pretraining (CLIP), few-shot transfer learning, ordinal learning, and Claude-assisted review.

The primary objective is to investigate how a model trained on an existing disaster dataset can adapt to a new disaster dataset using limited labeled target images.

## 2. Background and Motivation

Rapid building damage assessment following natural disasters is essential for:

- Emergency response and recovery planning
- Prioritization of structural inspections
- Infrastructure recovery
- Allocation of emergency resources
- Transportation accessibility and community resilience

However, obtaining large quantities of labeled building images immediately after a disaster is challenging.

This project explores AI-based approaches to address this limitation.

## 3. Research Objectives

- Investigate cross-disaster transfer learning.
- Evaluate few-shot adaptation using limited target labels.
- Compare conventional cross-entropy and ordinal learning methods.
- Investigate text prompts and image-reference selection using frozen CLIP.
- Explore Claude-assisted interpretation of uncertain predictions.

## 4. Datasets

| Dataset | Role | Classes | Image Type |
|---|---|---:|---|
| MV-HarveyNET | Source | 5 | Ground-level images |
| DoriaNET | Target | 6 | Oblique aerial images |

DoriaNET contains 1,458 building image crops.

### Key Challenges

- Differences in camera viewpoints
- Differences in damage class definitions
- Limited labeled target images
- Cross-disaster domain shift

## 5. Methodology

The research framework consists of the following components:

### 5.1 CLIP Source Model Training

- Pretrained CLIP ViT-B/32
- Training using MV-HarveyNET
- Partial fine-tuning of visual encoder blocks
- Visual projection optimization

### 5.2 Few-Shot Transfer Learning

The source model is adapted to DoriaNET using 10 labeled training images per class, resulting in 60 support images.

The following approaches are investigated:

- Direct transfer
- Cross-entropy adaptation
- Global ordinal learning
- Grouped ordinal learning

### 5.3 PromptSpam and Frozen CLIP

Different text prompts and image-reference selection strategies are investigated without updating CLIP model parameters.

### 5.4 Claude-Assisted Damage Review

Claude is used to interpret visible damage characteristics, explain uncertainty, and recommend human review when appropriate.

### 5.5 Implementation and Source code

The CLIP fine-tuning implementation is available in:

[CLIP Fine-Tuning Notebook](clip_finetuning.ipynb)

The notebook includes:

- Dataset preparation and preprocessing
- CLIP ViT-B/32 model initialization
- Supervised model fine-tuning
- Training and validation
- Test performance evaluation
- Classification report and confusion matrix

## 6. Experimental Results

### 6.1 Source Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 55.32% |
| Macro-F1 | 0.5360 |
| Within-one-class accuracy | 86.93% |
| Mean Absolute Error | 0.605 |

### 6.2 Few-Shot Transfer: Validation Results

| Method | Accuracy | Within ±1 Class | Macro-F1 |
|---|---:|---:|---:|
| Direct Transfer | 15.35% | 42.57% | 0.073 |
| Cross-Entropy | 24.75% | 50.99% | 0.244 |
| Global Ordinal | 27.72% | 57.92% | 0.258 |
| Grouped Ordinal | 29.21% | 59.41% | 0.271 |

Grouped ordinal learning achieved the highest validation performance among the evaluated methods.

### 6.3 Grouped Ordinal: Final Test Results

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 24.50% |
| Macro-F1 | 0.1837 |
| Within-one-class accuracy | 52.50% |
| Class-3-only baseline accuracy | 31.50% |

Despite improvements during validation, the selected model remained below the majority-class accuracy reference on the final test dataset.

### 6.4 PromptSpam Results

| Method | Accuracy | Macro-F1 |
|---|---:|---:|
| Fixed Descriptions | 34.25% | 0.2364 |
| Hybrid | 22.83% | 0.1955 |
| Grayscale Image Sets | 31.96% | 0.3193 |
| Grayscale Centroid | 33.79% | 0.3274 |
| Structural Prompts | 27.85% | 0.2760 |

PromptSpam experiments used a separate data split and target-label selection protocol. Therefore, these results should not be directly compared with the formal few-shot transfer results.

## 7. CLIP and Claude Demonstration

In the presented demonstration:

- CLIP predicted severe damage with a score of 0.430.
- The prediction was below the review threshold of 0.50.
- Claude identified uncertainty related to image quality and roof visibility.
- Human review was recommended.

This demonstration illustrates the potential role of AI-assisted interpretation in post-disaster assessment. Its effect on classification accuracy across multiple cases remains untested.

## 8. Limitations

- Differences between source and target datasets
- Limited target training samples
- Differences in damage class definitions
- Low generalization performance
- Uncertainty in image-based damage interpretation
- Limited evaluation of Claude-assisted review

The proposed approach is a research prototype and is not a substitute for professional structural inspection.

## 9. Future Work

- Investigate improved domain adaptation methods.
- Evaluate additional labeled target samples.
- Improve damage classification across individual classes.
- Evaluate Claude-assisted review systematically.
- Investigate applications in disaster response and transportation recovery.

## 10. Project Website

A standalone project webpage is planned at:

`docs/index.html`

The webpage will introduce the project, methodology, experimental results, and AI-assisted damage classification demonstration.

## 11. Team Members

| Name | GitHub |
|---|---|
| Bipin Sharma Pangeni | [bbipinpangeni-ux](https://github.com/bbipinpangeni-ux) |
| Yuechen Guo | [Yuechen-Guo](https://github.com/Yuechen-Guo) |
| Yiyao Xu | [yiyao98](https://github.com/yiyao98) |

## 12. Acknowledgments

This project was developed as part of the AI for Mobility course at the University of South Florida.

---

**University of South Florida | AI for Mobility | Fall 2026**
