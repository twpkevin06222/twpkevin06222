# Hallo, I'm Kevin 👋

<a href="https://github.com/twpkevin06222">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2BBC8A&vCenter=true&width=640&lines=AI+Engineer;Computer+Vision+%26+Vision-Language+Models;ML+Inference+%26+AI+Infrastructure;Research+%E2%86%92+Production" alt="AI Engineer · Computer Vision & Vision-Language Models · ML Inference & AI Infrastructure · Research → Production" />
</a>

**AI Engineer with 5+ years taking deep learning from research to production.** I work across the full ML lifecycle: data pipelines for large-scale imaging and video, training vision and vision-language models, and GPU-efficient inference with ONNX, TensorRT, Triton and vLLM. Most of my work is in healthcare, one of the hardest places to ship AI, and the same skills carry over to any domain.

🎯 **Open to:** ML Engineer · AI Infrastructure · MLOps roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-twpkevin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/twpkevin/)
[![Email](https://img.shields.io/badge/Email-Contact_me-2bbc8a?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tengwaipokevin@gmail.com)

---

## 🔬 Flagship: open-source digital pathology toolkit

An end-to-end stack for whole-slide images (WSI), designed to run well on modest GPUs.

```mermaid
flowchart LR
    A[🧫 Whole-slide image] --> B[patchology<br/>tissue detection · tiling]
    B --> C[pathotrain<br/>segmentation · detection · SSL · VLM/CLIP]
    C --> D[pathoinfer<br/>ONNX/TensorRT · Triton · vLLM]
    D --> E[Slide-level outputs<br/>parquet · overlays]
```

| Project | What it solves |
|---|---|
| [**patchology**](https://github.com/twpkevin06222/patchology) | Turns gigapixel H&E slides into clean training tiles: tissue detection, artifact removal, square or hexagonal grids (OpenSlide / fastslide backends). |
| [**pathotrain**](https://github.com/twpkevin06222/pathotrain) | One training framework for segmentation, detection, image synthesis, self-supervised learning, VLM and CLIP, with SOTA models for the GPU-poor. |
| [**pathoinfer**](https://github.com/twpkevin06222/pathoinfer) | Slide-level inference: stitches tile predictions into seamless outputs, with ONNX/TensorRT runtimes and Triton/vLLM serving. |

## 🏆 Selected work

- **[Deep Attention Network for BraTS20](https://github.com/twpkevin06222/Deep-Attention-Network-for-BraTS20)**: deep supervised attention networks for pixel-wise brain tumour segmentation (Data & Knowledge Engineering Group, OVGU Magdeburg).
- **[Trauma THOMPSON Challenge 2025](https://github.com/twpkevin06222/trauma_thompson)**: SOTA models on trauma resuscitation videos for surgical workflow understanding.
- **[mlops](https://github.com/twpkevin06222/mlops)**: notes and workflows for taking models to production.

## 🌱 Now

- GPU performance engineering: profiling, inference optimisation, cost per slide
- Kubernetes GPU scheduling, Slurm and cluster observability
- LLM/VLM serving with vLLM and Triton

## 🔧 Tech stack

**Modelling** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

**Serving & infra** &nbsp;
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/Triton-76B900?style=flat&logo=nvidia&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Pathology** &nbsp;
![OpenSlide](https://img.shields.io/badge/OpenSlide-2bbc8a?style=flat)
![WSI](https://img.shields.io/badge/Whole--slide_imaging-2bbc8a?style=flat)

## 📈 Activity

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=twpkevin06222&show_icons=true&hide_border=true&theme=transparent&title_color=2bbc8a&icon_color=2bbc8a" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=twpkevin06222&layout=compact&hide_border=true&theme=transparent&title_color=2bbc8a" alt="Top languages" />
</p>

**Recently:**
<!--START_SECTION:activity-->
1. 🎉 Merged PR [#90](https://github.com/twpkevin06222/pathotrain/pull/90) in [twpkevin06222/pathotrain](https://github.com/twpkevin06222/pathotrain)
2. 💪 Opened PR [#90](https://github.com/twpkevin06222/pathotrain/pull/90) in [twpkevin06222/pathotrain](https://github.com/twpkevin06222/pathotrain)
3. 🎉 Merged PR [#89](https://github.com/twpkevin06222/pathotrain/pull/89) in [twpkevin06222/pathotrain](https://github.com/twpkevin06222/pathotrain)
4. 💪 Opened PR [#89](https://github.com/twpkevin06222/pathotrain/pull/89) in [twpkevin06222/pathotrain](https://github.com/twpkevin06222/pathotrain)
5. 🎉 Merged PR [#27](https://github.com/twpkevin06222/pathoinfer/pull/27) in [twpkevin06222/pathoinfer](https://github.com/twpkevin06222/pathoinfer)
<!--END_SECTION:activity-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/twpkevin06222/twpkevin06222/output/snake-dark.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/twpkevin06222/twpkevin06222/output/snake.svg" />
</picture>
