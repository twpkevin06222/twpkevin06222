# Hallo, I'm Kevin 👋

<a href="https://github.com/twpkevin06222">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2BBC8A&vCenter=true&width=640&lines=AI+Engineer;Computer+Vision+%26+Vision-Language+Models;ML+Inference+%26+AI+Infrastructure;Research+%E2%86%92+Production" alt="AI Engineer · Computer Vision & Vision-Language Models · ML Inference & AI Infrastructure · Research → Production" />
</a>

**AI Engineer with 5+ years taking deep learning from research to production.** I work across the full ML lifecycle: data pipelines for large-scale imaging and video, training vision and vision-language models, and GPU-efficient inference with ONNX, TensorRT, Triton and vLLM. Most of my work is in healthcare, one of the hardest places to ship AI, and the same skills carry over to any domain.

🎯 **Open to:** ML Engineer · AI Infrastructure · MLOps roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-twpkevin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/twpkevin/)
[![Email](https://img.shields.io/badge/Email-Contact_me-2bbc8a?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tengwaipokevin@gmail.com)
[![CV](https://img.shields.io/badge/CV-Download-EA4335?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1n2HXNdhvn_YZL2DdkzGQeKMqXZyHcBC7/view?usp=drive_link)

---

## 🔬 Flagship: open-source digital pathology toolkit

An end-to-end stack for whole-slide images (WSI), designed to run well on modest GPUs.

```mermaid
flowchart LR
    A[🧫 Whole-slide image] --> B[patchology<br/>tissue detection · tiling]
    B --> C[pathotrain<br/>segmentation · detection · SSL · VLM/CLIP]
    C --> D[pathoinfer<br/>ONNX/TensorRT · Triton · vLLM]
    D --> E[Slide-level outputs<br/>parquet · overlays]
    E --> F[PathoLamina<br/>deck.gl viewer · annotations · provenance]
    F -. analysis jobs .-> D
```

| Project | What it solves |
|---|---|
| [**patchology**](https://github.com/twpkevin06222/patchology) | Turns gigapixel H&E slides into clean training tiles: tissue detection, artifact removal, square or hexagonal grids (OpenSlide / fastslide backends). |
| [**pathotrain**](https://github.com/twpkevin06222/pathotrain) | One training framework for segmentation, detection, image synthesis, self-supervised learning, VLM and CLIP, with SOTA models for the GPU-poor. |
| [**pathoinfer**](https://github.com/twpkevin06222/pathoinfer) | Slide-level inference: stitches tile predictions into seamless outputs, with ONNX/TensorRT runtimes and Triton/vLLM serving. |
| **PathoLamina** ([▶️ demo](https://www.youtube.com/watch?v=-QDtN-UNEDc)) | Web platform for whole-slide images: projects and slide upload, a fast deck.gl viewer, millions of AI annotations with editing and provenance, and pathoinfer analysis jobs. |

## 🏆 Selected work

- **[Deep Attention Network for BraTS20](https://github.com/twpkevin06222/Deep-Attention-Network-for-BraTS20)**: deep supervised attention networks for pixel-wise brain tumour segmentation (Data & Knowledge Engineering Group, OVGU Magdeburg).
- **[Trauma THOMPSON Challenge 2025](https://github.com/twpkevin06222/trauma_thompson)**: SOTA models on trauma resuscitation videos for surgical workflow understanding.
- **[scaenographia](https://github.com/twpkevin06222/scaenographia)**: local-first 3D house reconstruction from a 2D floor plan and a walkthrough video, with prompt-based interior design in three.js.
- **[img2print](https://github.com/twpkevin06222/2d-to-plastic)**: turns a photo into a multi-colour, print-ready 3MF for Bambu Lab 3D printers ([demo video](https://www.youtube.com/watch?v=bRVWlu7py5o)).

## 🌱 Now

- GPU performance engineering: profiling, inference optimisation, cost per slide
- Kubernetes GPU scheduling, Slurm and cluster observability
- LLM/VLM serving with vLLM and Triton

## 🔧 Tech stack

**Languages** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

**Modelling** &nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-A8B9CC?style=flat&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![Unsloth](https://img.shields.io/badge/Unsloth-1BB38D?style=flat&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABQAAAAUCAYAAACNiR0NAAAEz0lEQVR42n2UWWxUZRhAz3%2FvnYVOOwszFFrsAkinQGmDtCraB5aEKMhWFg0VookNEckgaCSGKJIgbxVQYjAuFGIkLMEHo5bNtEUqRkAQCkNLSanATFtKO52Wmblz7%2F19gBj6oOfxezj5Hr7vCCmlJoQwDClXYVmfqoriBkRLvFs09d6idbCXXj2BbpkIYLQzk%2Bm%2BXF7KLsJncyKRgEDwEAFgGMZ6RVV3CiCSjMuvOi%2BI8%2F130U2TlJkmYRoMmjpDmAylUygIAg4Xb41%2FmjX50wEeaUEYhrFGVdU9gLwUi%2FJxW5MYMHQwLVIaZHtGkqnZ8Sl2%2FEloS%2FZz4M5lnKpGv5Hi1bwyvixbgENRH25omKalKgptg71sunZCGFISTyUZPyaXSj2LnjMXibS2E%2B3o5Nqly3ywfRunZ4xmz6VGfKqDLn2IV56YyrfTqpBIhCWlTJpp1l%2BppzMRY0BPMLNgEoWNN%2FhsyzaudLTzOF63hzdWrSYv9DJbOs4wwlKI6HF2TZ1HaNwzCCmldfhui9jRfhbTNCgZW8hTJ2%2Bybu3afyVZWVnE4%2FFh4uVz51G%2B%2B30%2BbG0gS7Hh0hz8Wvk6im6Z4vtImAeGTtKuMLPPzuaN71IwrpC9e%2FcSDoepra0lEAhQXV3NihUrADh8%2FCeS351iTsEkEuk0PfoQ%2BzovobXEu2mJd9OdjDNnbAl%2F7DxCLPmAyTm5hMNh8vPzqampwev1UlhYSEVFBbNmzSIUCnHg6zpeW%2FYNv2gCl9A43tOO9tdAF92pIQakQa6u0dB4GiEEvzU3kz1qFOfOnaO8vJxly5aRSqWora0lGAyyuGoJhw8ewnm7D3%2BWG2MwQWcyhhZNDRJPp9AcdryxFDfabwAQCoWIxWKsXLmShoYGzp8%2Fz%2BzZs2lubmbr1q2omgZCkO4bwOVxEiOBgURREFhITNPE43ZT%2BXwlQgiKioqoq6sjGAzS1NREIBDA5%2FPhcrlwu9309%2FWhSbCcNtKmgV2oOBQNJT%2FDg6ooyJROva2f5%2BbNxbIs1q1bxyc7dlBcXMzb69dTWVlJaWkp%2B%2FfvZ8OGDQghyHZ7EXnZJFJJXDY7Y%2BwutArvWDw2J3ErQetAD9MdKtMmTaGjO8o7Gzdy6OBBFixaiN%2Fvp7GxkWPHjlFfXw%2FA%2FCWLuWFLoukGpl2lJMOPkFLKpecO8XO0FYfDQY1jHAszCzh7qoHcogk0nTzFF7s%2Fp%2BqF%2BRyt%2FxGAwOgcFi2uYs3aN%2Bk0hohEI1zouM7yylkPD7vx%2Fi0xt3k%2FHtWBzW4j0%2Bak3JNDl5pmXiwDR2uEsdUvcqRmM4GcPJZWVZEzZjS370a43d6BnohTUVbKxOIgwpSWVBCEWurZ3f47uc5MkqaBbhlIS1Lg8ePMdCGu3GF7%2FkzyC%2FPo6bnH1fB1MNMEJxRSVlqCx%2BN9VBvTtISioFsG1ReOih%2Bi18lxZCIQKAiG0An2KnyUPYMRnkyutrahJx9QGnySksnFeLy%2BYS85LF9J0%2BC9ayfEvs6LOBSVDLuD7ITCJmUydkWh%2B14XEwvyKJsyGY9vuIhhgZVGSEXd9WgmT%2FbcFHV%2FX%2BTP%2Fggr4qN41jaSEd4MSoJBRvr9%2FC9SSu1RtVeb0uwzpGlKKS0ppbx2PyrDbW2yuysqH8eyLPlf%2FAPy2Evsl3ul2QAAAABJRU5ErkJggg%3D%3D&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)

**Serving & infra** &nbsp;
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/Triton-76B900?style=flat&logo=nvidia&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat&logo=vllm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

**Workflow** &nbsp;
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)

**Databases** &nbsp;
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

**EDA** &nbsp;
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABQAAAAUCAYAAACNiR0NAAAFdUlEQVR42lWUX2xb9R3Fz%2B%2F3u7ZvYqdx48SJbxKTNEk1YrXNPzZaVAIJg6WtoJ0WaeyPOioQLQHBw0TKk4sqgagQdOpT21G1D9DImRBsSxjqqGgpXQodbfGaNLFK7PxzYjv%2Bk%2Fjfvb73fvfQamLn5Tydj87LOQw%2F0uDgoBgdHTX8fn%2Bdrqs7u3q2vzEX%2BWHb%2FNw8TDJRV%2BuGonhuBYOTb%2Ff19V0ZGBiI%2Bv1%2BfuTIEWKM0Y9ZCAQCAgAOHTq0%2B%2BSZcz9cvPQ1Xf78r5SILZNhEmUya0REFI%2FH6fr1b2nk%2FPmFY8eOvQbG%2Fo8jAODkyZOW%2Ffv3688fODD862d%2Fd6bVJW%2BsiVwgZ2gc4aKNOZt9WM8kUeGogN1uJ0VR4PP5NhCZv%2Bjq7OobHx%2F%2Fm8%2Fn09rb2xl6e3slAHj%2BwIHhi19epptXL5VCb%2B8y6MMXiM7%2BgW6ef5eSeY0S8RgRESXiaTJ0IiIyiUi7cuUq%2Fen9979ijCEQCAgRiUTMo0ePDO3d%2B8v3eh%2FdWYosr0rp2Ar3WvOAxYZYKoOY7AXpJaQz65i4fRwFLYEyqZ6Fw3Oio6NDE5JoFkIkhoeHr4nTp0%2FXynLZx8%2Fs22vjjLO6uhq%2BLCmYDV5Dk5Mjl82jWN%2BFhsY2hOZvYFP391iIrMLMt6KlxQur1crr6%2BvZ0lJ0h8tVdY4HAoEd3d3dTsEFQjPTnEjCNt9PkGjZjcloHg3lOtTUAgoqg2XDNOZnLSglHkOtx4XycjsMw2AAjP7%2Bfqeqqi%2BLoaGhjwd27alenAtRLPgGW41N4244j0f6nsH3CQYxexmmQ4FW5cbc0gj0eB%2F27NqHzFoKQkiQbTYAoMrKDSwYDCaldHL1QXu5jJX5f7POVhk2%2BzwWl6dx58uvUdu8D5Opp2GZmUKhgsNu6UFnZz%2BKWg7VLjfS6TQcdjsACCEEmpqanpbUUsnM5jWuFhZhka1grAINXhkN2gKWY29BV9pwKXgXkc%2BSaNryIs6MX8dP22Qc%2FH0Pkuk0yirsMHUdNlmGYZhcAoBioYBCLofMehKaRsgUrWBoRNaswq10AkllE9T%2FrCG6lEEk48Q2LQe1kINaLEIrFGAYOgBA0zRT4lzwalcl6jb9HJHiVpREDaoaGnF7fQ3Xo3PobHwcyuYUtJ%2BtwBmcgGJR8NvfPIfqKhtUleCuqfnfSjZudHKpzF5xO5vLt3d07SQAvKQD8VgUjgrCjmw5Bno6MTo1AqvbhQe2%2Fwr8736sh1oRbnoINZUOmKYBzoVpmiabmZmZ5JnV1dHFhXkGgHRdg0UCAELtwjoGdvajaBpYF0Vk1Thau7ugPDWEwmfvIPyPD6AxCZwLAEA0GmWRSGSUm5BPfXHxizQAwblEpZIOtajB6nRgaTmGu%2BEQjA0GVKuGxfAcylu2I9W8Bz25fyH00ZuYDU0TAIyNjcXPnj17SkxMfJX1NnqzSn39LkVR9OnpkKirq4Xi8YBzjlQ6hfRCEmaSobZCgae6Eu4tDyN4exK%2B9W8ws5IpFSqbpc%2FHPj02ce2bMREIBMThw4evtbZsfoLAmzs7t6iyLAvDMJjNZoPb7UaLqw3NrmZ4mxpgsVghWyQw92ZMLqQ0qe1R64UL%2F%2Fx269ZtQwB00d7eznp7e8WD7Q99cufOrSeqq6sbq6qqGOfcBADTNNlaMQdVL8JRbgdjzLy3jEoquVqky1eufldSl588ePDV9ODg4L1zJCJ23zf%2B8fXX%2Faf%2F%2FMH8bDhMpVKJiIh0w6BsNkv3TsukSCRCIyMj%2BmuvvHL0xo0bzvtZDgASADDGiIgYYywF4E2v13sqHlt5yePx7C4rK%2BtIJpNU1DTUezwsn8%2FfnJqaGnM4HH85fuLEreMnTsDv9%2FP7zfFfnsOl%2FMUBc%2BsAAAAASUVORK5CYII%3D&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat&logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAABQAAAAUCAYAAACNiR0NAAAEOklEQVR42l2UT2hdRRTGv3Nm7nv35vYlfbE1ktY2ldgqxhaKIG1tMaKlFBdtBRVcuBGxG1Fw3Zu3luKiKHYnuAtuBRU01IJubJU0aIKW2Pw1Mcl79%2FW%2Bd%2F%2FOHBe3SWMOzGbOnB%2FffOfMELaFiDARWQC4u7HRNxetjmYFnrUwjwEAWVrRSt05PrT3h37qD3fWAADthE1NTe1arlXfzUxx2Ygd1o4DYi7PWIsiz6GY%2F3KIrw96uz8fGRiItkMZAAIJmIjsjwt3D8%2F7egKuc1UUDRdFIUkc26TTNUm3a9IksdYaIcXDync%2Fnus2b0zMTj9FRDYIAgYACkS4QWR%2FmpsbDm33e3KcA50oKhhgATEzwESwAuSFQZYZWBHLTLbe36e1NQuP9%2FkvP923f0ZEWGNsDMvLy%2F6tzvq49rwD3SjKmchhIhADWWawEaYIoxRxUiDPLSyEFRM782G%2B99H6%2FpW1%2B%2BMicnJsbCwmAPhudvoD6vE%2BicKwUEwaADpxgY0wxnorQZIZAKVSoodNtAIYY4q%2B%2Bm7tk%2F3o%2FZdOXKWWtOo%2Fzy7dEq2GulEsnaTgjTBBq50iNxZMAG2n7AyCZaXJIZl%2F%2FtCTx%2FWNmcUz61F8qBnGEqcFZ4WFtQICoLhURFwCrRFAts8GAAGbPBd2nAPTq4tn9PTf68cSS8iyRGBAyf0EcZgiSwuIEZAiOK6G3%2BfC63XBmiAWECsPwQQhVkjS7JhWzAOSGbQW2%2Bg2U2RxDhFseSUA0ErQXumg6jvw6x5qe3w4roaIlGALEBFZYwb1v3c3aK2VohtGYMUgpv%2FdiICSLkDayZFEGcLVDmqP9MDvd%2BH6FZDDIEVgw9BRK%2FnHZBaqoh%2FACCBARIAtBaVkYgIRweQGzaU2wpUIXq0Cr%2B6hVidxPLWk673%2BZGe9DZvnZJIMRZJCrIWqONCeC1WtgLSGWAtYC6CEki5Vd8IUUTOhttshGuidpJuT9%2BqfXvvqdnO1ddAkiYgVBkpFrDV0jwuvvw%2FenjpUxYGIhZgHf0FptGWlqaqx8OKpw8f59NGDTSdJr7EhEsCSViCtQcwQY5G1I4SzC1ib%2BhPhvUUUcVrmtQIRQaxYp%2BrSbr%2Fn2lujz62pIAj44sVLk79OTp%2FPcwyKmByA2uwIMYFYwRYFsjBCvB6iiNPSV8VFxfd1lYo7F8%2Bfvjy01y8YAEZHR6Jjz%2Bx7s8evLDA7jogUgNituRF54JuGGIPuypqsz8wWzd%2Fv6XRucenIvv43RkcGIgDgRqNhgyDgK1femRk5Mni2VqverlR7NKBYyrBby1orgJB2yPV2ad9Vvw1Vi1c%2BfPvsH0EQcKPRsFsjt7kxPj6x6%2BtvfrkctjvvxXH2RNnVzU8YAAm8qjPbW%2B%2B5funVU59duPDC%2Fc1a7HiV2J64eXOy%2FsWX3452O9lRCxkEAGZa8lz3zuuvnZg4d%2B7kxs4aAPgPex1XO7ybgzMAAAAASUVORK5CYII%3D&logoColor=white)

## 📈 Activity

<p>
  <img height="165" src="./profile/stats.svg" alt="GitHub stats" />
  <img height="165" src="./profile/top-langs.svg" alt="Top languages" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/twpkevin06222/twpkevin06222/output/snake-dark.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/twpkevin06222/twpkevin06222/output/snake.svg" />
</picture>
