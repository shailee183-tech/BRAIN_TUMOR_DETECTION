# Task-Driven Rician Denoising for Brain Tumour Classification from MRI

**Conference paper:** SMARTCOM 2027 (Springer LNNS)  
**Authors:** Shailee Singh; Dr. Bikram Singh Solanki; Dr. Tripty Singh  
**Affiliation:** Amrita Vishwa Vidyapeetham, Bengaluru, India

This repository organizes the paper, the recorded experimental metrics, notebook-generated figures, training-history logs, and reproducibility documentation for the study.

## Research scope

The work evaluates three-class brain tumour **classification** (meningioma, glioma, pituitary) under simulated Rician noise. It does not perform tumour segmentation, pixel-level detection, or clinical diagnosis.

Four classification pipelines are compared:

1. Clean-trained ResNet50 evaluated on noisy MRI.
2. Noise-augmented ResNet50.
3. Conventional DnCNN restoration followed by the clean-trained ResNet50.
4. Task-driven DnCNN restoration followed by the frozen clean-trained ResNet50.

A separate 50-image restoration comparison at σ = 0.10 evaluates BM3D, conventional DnCNN, and task-driven DnCNN using PSNR and SSIM.

## Repository contents

- `paper/` — conference paper in PDF and editable DOCX formats.
- `figures/` — actual notebook-output figures plus an explicitly labelled explanatory framework schematic.
- `results/tables/` — classification, restoration, dataset-distribution, and patient-wise split CSVs.
- `results/training_histories/` — epoch logs extracted from executed notebook output.
- `docs/` — project report and reproducibility notes.
- `src/` — notes about source-code synchronization.
- `notebooks/` — intentionally empty; add your final executed `.ipynb` manually.
- `data/` — dataset instructions only; no MRI data are included.
- `results/checkpoints/` — no checkpoint files are included because the notebook only reports their existence in Google Drive; the binary checkpoint files were not provided here.

## Dataset

Cheng Brain Tumour MRI Dataset (Figshare, Version 5):  
https://figshare.com/articles/dataset/brain_tumor_dataset/1512427/5

Download the dataset from Figshare and follow `docs/DATASET_AND_REPRODUCIBILITY.md`. The original dataset is deliberately not bundled in this ZIP.

## Key recorded results

### Classification

At σ = 0.05, task-driven DnCNN + ResNet50 recorded Macro-F1 = **0.8798**, compared with **0.8776** for noise-augmented ResNet50. At σ = 0.10, 0.15, and 0.20, the noise-augmented classifier recorded higher Macro-F1 than the task-driven pipeline. The task-driven method outperformed conventional DnCNN + ResNet50 on Macro-F1 at all four tested noise levels.

### Restoration (50 test images, σ = 0.10)

| Method | Mean PSNR (dB) | Mean SSIM |
|---|---:|---:|
| BM3D | 20.5024 | 0.4475 |
| Conventional DnCNN | 30.5667 | 0.7238 |
| Task-driven DnCNN | 26.1900 | 0.4465 |

Conventional DnCNN achieved the strongest recorded pixel-level restoration metrics. Do not interpret task-driven denoising as universally superior.

## Add the notebook

The executed notebook was inspected to extract the results and figures, but it is **not included in this ZIP**, as requested. Add `PROJECT_ON_BRAIN_TUMOR.ipynb` manually to `notebooks/` before publishing the repository.

## Source-code status

No standalone source-code files were supplied separately. The notebook contains the experiment implementation. The `src/README.md` explains how to synchronize and split the actual notebook code into maintainable modules without inventing implementation.

## Important limitations

- The restoration evaluation covers 50 test images at σ = 0.10.
- No external multi-centre validation or repeated-seed statistical analysis is reported.
- Grad-CAM is qualitative and is not tumour segmentation.
- This is a research classification experiment, not a clinically validated diagnostic system.
- See `docs/DATASET_AND_REPRODUCIBILITY.md` for implementation details and known verification points.

## Reproducibility

See:
- `docs/PROJECT_REPORT.md`
- `docs/DATASET_AND_REPRODUCIBILITY.md`
- `results/tables/`
- `results/training_histories/`

Do not upload the original MRI dataset or private credentials. Check conference submission requirements and declarations separately before final submission.
