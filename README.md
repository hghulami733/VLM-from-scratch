# Vision Models From Scratch

This repository contains **two independent deep learning projects implemented fully from scratch in PyTorch**. No pretrained backbones, no shortcuts, no copy-paste architectures. The goal is *understanding and control*, not leaderboard chasing.

If you are looking for a plug-and-play model, this repo is **not** for you.

---

## 1️⃣ DeiT (Data-efficient Image Transformer) — From Scratch

A clean, minimal re-implementation of **DeiT-style Vision Transformers**, trained end-to-end without any pretrained weights.

### What is implemented

* Patch embedding layer
* Learnable positional embeddings
* Multi-Head Self-Attention
* Transformer encoder blocks
* Classification head
* Knowledge distillation mechanism (teacher–student setup)

### Dataset

* **MNIST**, adapted to 3-channel images
* Patch-based tokenization applied directly to raw pixels

### Key characteristics

* Pure PyTorch implementation
* No `timm`, no HuggingFace ViT
* Explicit tensor reshaping and attention math
* Educational hyperparameters (small depth, small heads)

### Why this matters

Most "ViT implementations" are wrappers around existing libraries. This one forces you to understand:

* Why attention scales the way it does
* How patch size impacts representation
* Where positional information actually enters the model

If you cannot explain every tensor shape in this notebook, you did **not** understand Vision Transformers.

---

## 2️⃣ Vision-Language Model (VLM) — From Scratch

A **fully custom Vision-Language Model** trained on a synthetic dataset generated on the fly.

This is *not* CLIP re-training. This is building the idea from the ground up.

### Dataset (Synthetic)

Images are programmatically generated with:

* Simple geometric shapes
* Multiple colors
* Relative spatial positions

Text descriptions are generated to match each image.

Example:

> "a red square at the top-left"

### Model Architecture

* Vision encoder (CNN-based)
* Text encoder (Transformer)
* Shared embedding space
* Contrastive loss with temperature scaling

### What is explicitly implemented

* Image generation pipeline
* Text tokenization logic
* Vision encoder
* Text encoder
* Contrastive alignment loss

### Why this matters

Most VLM repos hide the hard parts behind massive datasets and pretrained encoders.

This project proves you understand:

* Cross-modal representation learning
* Why contrastive learning works
* How alignment emerges from loss design, not magic

If you remove the dataset scale excuse, only architecture and loss remain. That is the point of this project.

---

## What this repo is **NOT**

* ❌ Not production-ready
* ❌ Not benchmark-optimized
* ❌ Not pretrained

## What this repo **IS**

* ✅ Architecturally honest
* ✅ Research-oriented
* ✅ Resume-worthy for **Applied AI / ML Engineer** roles

---

## Requirements

```bash
python >= 3.9
torch
numpy
matplotlib
Pillow
torchvision
```

---

## How to run

Each project is self-contained in its own notebook:

* `DeiT_from_Scratch.ipynb`
* `VLM_From_Scratch.ipynb`

Open and run top-to-bottom.

No hidden dependencies. No tricks.

---

## Who should read this repo

* ML engineers who want **real understanding**
* Researchers prototyping custom architectures
* Anyone tired of black-box AI

If you already know everything here, good — you can verify it.
If you don’t, this repo will expose the gaps brutally.

---

## Author

**Hamid Gholami**
Applied AI Engineer — NLP, Vision, Multimodal Systems

---

### Final note (read carefully)

If you cannot rebuild these models without this code after studying it, then you only *ran* the notebook — you did not *learn* it.
