# Vision Transformers (ViT) and CLIP: From Video Foundations to Multimodal LLMs

*Lecture Preparation Guide & Teaching Material*

---


- [CLIP Stanford course video](https://youtu.be/mQOK0Mfyrkk?si=eMlJNLYtBB4JhPc0)


## 1. Material (Stanford CS231n — Spring 2025)

**Stanford CS231n (Spring 2025): Deep Learning for Computer Vision**, available for free on the **Stanford Online** YouTube channel. It directly covers the exact progression from vision fundamentals and video architectures to Vision Transformers, CLIP, and Multimodal LLMs (like LLaVA).

- specific lectures on the **Stanford Online** YouTube channel in order to build your foundation:

| Order | Lecture | Why It Fits Your Prep |
| :--- | :--- | :--- |
| **1** | **Lecture 5 & 6: CNNs & CNN Architectures** | Establishes spatial inductive biases (translation equivariance, local receptive fields) so you can contrast *why* Transformers throw them away. |
| **2** | **Lecture 10: Video Understanding** | Covers the basics of video models first: clip sampling, early vs. late fusion, 3D convolutions (C3D/I3D), two-stream networks, and how temporal dimensions blow up compute. |
| **3** | **Lecture 8: Attention and Transformers** | Walks through self-attention and transitions directly into **Vision Transformers (ViT)**—treating image patches as tokens. |

- [🛝 Slides](https://cs231n.stanford.edu/slides/2026/lecture_8.pdf)

- [📹 video Stanford CS231n Vision Transformers](https://youtu.be/RQowiOF_FvQ?si=kCRox4AdfVVh0MFD&t=3882)

| **4** | **Lecture 16: Vision and Language** | Deep dive into **CLIP**, contrastive learning, zero-shot transfer, and how vision encoders plug into LLMs (e.g., LLaVA, Flamingo). |

> **Supplementary Option:** **MIT 6.S191 (Introduction to Deep Learning)** on YouTube also offers concise, high-level visual lectures on Transformers and multimodal architectures if you want a faster refresher.

---

## 2. Core Lecture Material & Talking Points

When teaching **ViT** and **CLIP** as the bridge between images/video and Large Language Models, structure your talk around three core ideas:

### A. Vision Transformers (ViT): "Images as Sentences"

Before ViT (Dosovitskiy et al., 2020), computer vision relied on Convolutional Neural Networks (CNNs) sliding local filters across pixels. ViT proves that a standard NLP Transformer works directly on images without convolutions.

![Vision Transformer (ViT) Architecture](images/vit_architecture.png)

* **Patchification:** Split an image (e.g., $224 \times 224$) into a grid of fixed-size patches (e.g., $16 \times 16$, yielding $14 \times 14 = 196$ patches).
* **Linear Projection:** Flatten each patch into a vector and multiply by a learnable embedding matrix to create **patch tokens**—mathematically identical to word embeddings in an LLM.
* **Positional Embeddings & `[CLS]`:** Because self-attention is permutation-invariant, add learnable 1D positional embeddings so the model knows spatial order, plus a prepended `[CLS]` token to aggregate a global image representation.
* **Extension to Video (ViViT / TimeSformer):** Video models extend this by slicing 3D spatio-temporal **tubelets** ($t \times h \times w$) and factorizing attention across space and time to avoid $O(N^2)$ memory explosions.

---

### B. CLIP: Aligning Vision with Language

A standalone ViT only predicts fixed class labels (such as ImageNet's 1,000 categories). **CLIP** (Contrastive Language–Image Pre-training, Radford et al., 2021) connects a vision encoder (ResNet or ViT) to a text Transformer so both modalities share the same embedding space.

![CLIP Contrastive Pre-training Architecture](images/clip_contrastive_pretraining.png)

* **Contrastive Pre-training:** Given a batch of $N$ `(image, caption)` pairs scraped from the web, CLIP encodes all $N$ images and $N$ texts into L2-normalized vectors.
* **The Objective:** Maximize cosine similarity along the $N$ true pairs on the diagonal of the $N \times N$ similarity matrix, while minimizing similarity for the $N^2 - N$ mismatched off-diagonal pairs (symmetric cross-entropy / InfoNCE loss).
* **Zero-Shot Transfer:** At inference, turn class names into text prompts (e.g., `"a photo of a {label}"`), embed them, and pick whichever text vector sits closest to the image vector—requiring no task-specific fine-tuning.

---

### C. Why This Matters for Multimodal LLMs (VLMs)

Conclude the lecture by connecting ViT and CLIP to modern Vision-Language Models (such as LLaVA, GPT-4V, and Gemini):

1. **Frozen Vision Backbone:** Modern VLMs rarely train vision encoders from scratch; they take a pre-trained **CLIP (or SigLIP) ViT** because its patch features are already aligned with human language semantics.
2. **The Connector (Projector):** A lightweight Multi-Layer Perceptron (MLP) or cross-attention module maps the ViT's patch tokens directly into the LLM's word-embedding space.
3. **Unified Sequence:** To the LLM, an image or video is simply a sequence of **visual tokens** concatenated right alongside text tokens.
