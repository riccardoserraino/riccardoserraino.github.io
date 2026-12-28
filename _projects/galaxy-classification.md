---
title: Galaxy Classification with Deep Learning
short_title: Galaxy Classification (AN2DL)
subtitle: Ten galaxy shapes from a small, partly corrupted dataset, with CNNs, Vision Transformers and pseudo-labels.
degree: msc
order: 5
kind: Course challenge · Artificial Neural Networks and Deep Learning
role: Team member, team WalterAI
period: 2026 – 2027
place: Politecnico di Milano
team: with Giuliano Livi, Enrico Castelli, Matteo Giovanelli
cover: /assets/images/projects/galaxy-classification/cover.webp
cover_fit: cover
cover_bg: "#ffffff"
summary: In a team of four, cleaned a corrupted dataset and compared CNNs (EfficientNet, ConvNeXt) and Vision Transformers (DINOv3) with pseudo-labels and self-training, reaching a weighted F1 of 0.873 with a DINOv3 ViT-L.
tags: [Python, PyTorch, timm, scikit-learn, Vision Transformers, Pseudo-labelling]
links:
  - label: Repository
    url: https://github.com/WalterAImade/Galaxy_classification
    icon: github
metrics:
  - value: "0.873"
    label: weighted F1, public leaderboard
  - value: "10"
    label: galaxy morphology classes
  - value: 1,338
    label: corrupted training images found and removed
pipeline:
  - title: Clean
    text: Embeddings and clustering exposed non-galaxy images and relabelled copies; 2,990 clean images remain.
  - title: Train
    text: Strong augmentation, AdamW with cosine schedule, label smoothing, 5-fold cross-validation.
  - title: Pseudo-labels
    text: Each generation also learns from the confident predictions of the previous one on the test images.
  - title: Transformers
    text: DINOv3 ViT-L self-trained from a teacher of its own family gave the best model.
---

## The challenge

Classify 256×256 telescope images of galaxies into **10 morphology classes**, scored by the **weighted F1** on 14,736 test images. The training set had 4,328 labelled images, of which **1,338 were deliberately corrupted**.

{% include figure.html src="/assets/images/projects/galaxy-classification/classes.webp" caption="Examples of the ten classes." %}

## Cleaning the data

Image embeddings and K-means exposed **332 non-galaxy images** and **998 brightened copies** of other images with swapped labels. With a few more bad images removed, **2,990** training images were kept.

## From CNNs to transformers

The models grew in steps, each one checked on the leaderboard:

| Step | Model | Public F1 |
|---|---|---|
| First baseline | EfficientNet-B0 | 0.720 |
| Modern recipe | ConvNeXt-T, class-count matching | 0.798 |
| Pseudo-labels | ConvNeXt-T/S, several generations | 0.830 → 0.855 |
| Transformer ensemble | DINOv3 ViT-B with ConvNeXts | 0.864 |
| Final | DINOv3 ViT-L, self-trained | 0.873 |

The final model is a **DINOv3 ViT-L/16** trained as a "noisy student" from a teacher of its own family, with 8-orientation test-time augmentation and per-class offsets that match the predicted class counts to the training proportions.

{% include figure.html src="/assets/images/projects/galaxy-classification/gradcam.webp" caption="Grad-CAM: where an intermediate model looks for each class." %}
