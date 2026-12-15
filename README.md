# Super-Vision: Unified Token-Native Spatial and Logical-Reasoning Computer Vision via Multi-Round VLM Post-Training

**Author:** Rohan Arun (`rohanarun@gmail.com`)  
**Target arXiv Category:** `cs.CV` (Computer Vision and Pattern Recognition)  
**Preprint PDF:** [`super_vision_paper.pdf`](./super_vision_paper.pdf)  
**LaTeX Source:** [`main.tex`](./main.tex) | [`references.bib`](./references.bib)

---

## Abstract

Dense computer vision systems are typically assembled as fragmented pipelines of task-specific neural heads—separate models for instance segmentation, keypoint pose estimation, monocular depth, GUI element grounding, and document OCR—none of which natively support relational or causal reasoning queries. In this work, we investigate whether off-the-shelf open-weight Vision-Language Models (VLMs) can be post-trained to perform *both* classical spatial vision and logical-reasoning localization through a single, purely token-native structured JSON interface with zero external mask decoders or architectural modifications.

We construct **Super-Vision-13** (4,340 training rows, 146 held-out evaluation rows) spanning 8 classical dense vision tasks (open-vocabulary segmentation distilled from SAM 3 on OpenImages V7, referring segmentation, pointing & counting, 17-keypoint human pose, GUI grounding, 3D relative depth & oriented boxes, grounded document OCR, and 3-frame video tracking) and 5 reasoning-grounded localization tasks where pixel appearance alone is insufficient (counterfactual support physics, meaningful absence localization, compositional SQL-over-pixels with negation and ordinals, gaze ray intent grounding, and causal hazard detection).

Across four distinct open-weight VLM families—`Qwen3.5-9B`, `Gemma-4-E4B-it`, `Ministral-3-8B-Instruct`, and `Inkling-2-Mini`—multi-round LoRA SFT with hard-task curriculum upsampling raises the 4-model mean deterministic reward from **21.93% to 65.70% (+43.77 pp)** and strict JSON format compliance from **10.6% to 89.6%**. On open-vocabulary polygon segmentation, a second-stage preference optimization pass (SMPO) over Hungarian-matched mask IoU further improves `Gemma-4-E4B-it` mIoU by **5.37×** (`0.0563 → 0.3023`) with **0.0%** false positives on negative prompts.

---

## Key Results (`N = 146`, 13 Tasks, Greedy `temp = 0.0`)

| Model Family | Base Macro | Tuned Macro (95% CI) | Δ (pp) | Strict JSON | Pass@0.7 |
|---|---:|---:|---:|---:|---:|
| **Qwen 3.5-9B** | 13.28% | **71.42%** `[66.8, 75.9]` | **+58.14** | 3.8% → 88.7% | 4.6% → **64.9%** |
| **Gemma 4 E4B** | **40.23%** | 66.86% `[62.8, 70.7]` | +26.63 | 33.8% → **93.8%** | 23.3% → 55.3% |
| **Ministral 3 8B** | 27.13% | 63.65% `[59.8, 67.5]` | +36.52 | 4.6% → 93.5% | 6.3% → 44.9% |
| **Inkling 2 Mini** | 7.08% | 60.87% `[55.8, 65.5]` | +53.79 | 0.0% → 82.6% | 6.7% → 50.1% |
| **4-Model Mean** | **21.93%** | **65.70%** | **+43.77** | **10.6% → 89.6%** | **10.2% → 53.8%** |

---

## Open-Source Artifacts

- **Dataset:** https://huggingface.co/datasets/rohanarun/Super-Vision-13-dataset
- **Models:**
  - `Qwen3.5-9B`: https://huggingface.co/rohanarun/Super-Vision-Qwen3.5-9B
  - `Gemma-4-E4B-it`: https://huggingface.co/rohanarun/Super-Vision (Stage-2 SMPO: https://huggingface.co/rohanarun/gemma4-e4b-sam3-seg-smpo)
  - `Ministral-3-8B-Instruct`: https://huggingface.co/rohanarun/Super-Vision-Ministral3-8B
  - `Inkling-2-Mini`: https://huggingface.co/rohanarun/Super-Vision-Inkling2-Mini
- **Training & Evaluation Code:** https://github.com/rohanarun/halo (branches `ft-gemma-seg`, `ft-hf-super-vision`, `ft-mistral-super-vision`, `ft-inkling-super-vision`)
- **Interactive Writeup & Visuals:** https://huggingface.co/spaces/rohanarun/super-vision-halo-writeup

## Building the PDF from Source

```bash
tectonic main.tex
```
