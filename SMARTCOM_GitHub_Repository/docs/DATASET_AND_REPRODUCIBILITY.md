# Dataset and Reproducibility Notes

## Dataset source

Cheng Brain Tumour MRI Dataset, Figshare Version 5:  
https://figshare.com/articles/dataset/brain_tumor_dataset/1512427/5

The notebook downloaded the archive from the Figshare versioned download endpoint. The dataset is not included in this repository.

## Dataset summary

- Images: 3,064
- Patients: 233
- Classes: meningioma 708, glioma 1,426, pituitary 930
- Image type: contrast-enhanced T1-weighted MRI
- Processed size: 224 × 224
- Recorded pixel range after preprocessing: 0.0 to 0.9857246 (before noise generation)

## Patient-wise split

| Split | Patients | Images | Meningioma | Glioma | Pituitary |
|---|---:|---:|---:|---:|---:|
| Train | 163 | 2,150 | 468 | 1,010 | 672 |
| Validation | 23 | 316 | 81 | 136 | 99 |
| Test | 47 | 598 | 159 | 280 | 159 |

## Preprocessing and noise

- Images were resized to 224 × 224.
- Per-image min-max normalization was used.
- Rician noise was synthesized with two independent Gaussian components.
- Noise standard deviations: 0.05, 0.10, 0.15, 0.20.
- Noisy images were clipped to [0, 1].
- The classification evaluation used NumPy generators with seeds `42 + int(sigma * 100)` for each noise level.
- The 50-image restoration evaluation used the first 50 images in the test-index ordering and generated noise over the complete test array using seed 52, then selected the first 50 noisy images.

## Training and model details directly available in notebook

- ResNet50 classification models were trained for 20 epochs each (clean and noise-augmented runs).
- Conventional DnCNN was trained for 10 epochs.
- Task-driven DnCNN was trained for 10 epochs.
- DnCNN architecture in the notebook: depth 17, 64 feature channels.
- Task-driven loss: cross-entropy + λ × MSE, λ = 10.
- Clean ResNet50 is frozen during task-driven denoiser training; gradients are allowed to flow through the classifier to the denoiser.
- Best task-driven validation Macro-F1: 0.8685 at epoch 7; validation accuracy 0.8766.
- Grad-CAM model: clean-trained ResNet50; target layer `model.layer4[-1]`.

Training epoch logs are in `results/training_histories/`.

## Recorded evaluation results

- Classification metrics: `results/tables/classification_test_results.csv`
- Restoration metrics: `results/tables/restoration_quality_sigma_010_subset.csv`
- Patient-wise split: `results/tables/patient_wise_split.csv`
- Class counts: `results/tables/dataset_class_distribution.csv`

## Environment recorded in notebook

The notebook output reports:
- PyTorch 2.14.1+cu130
- Torchvision 0.29.1+cu130
- CUDA available: True
- GPU: Tesla T4 (15.64 GB reported)

These are notebook environment records, not a guarantee that the same package builds or GPU are available on another machine. Install a compatible PyTorch/Torchvision build for the target CUDA environment.

## Important reproducibility caveats

- No standalone `.py` source files were supplied separately; the executed notebook is the implementation source. Add the notebook manually to `notebooks/` as requested.
- The notebook refers to model checkpoints stored in the user's Google Drive. Checkpoint binary files were not part of the supplied upload and are not included here.
- The exact optimizer and learning-rate configuration should be read from the notebook cells before attempting an independent re-run.
- BM3D is called as `bm3d.bm3d(image, sigma_psd=0.10)` and outputs are clipped to [0, 1]. The notebook does not establish additional Rician bias correction or variance stabilization.
- SSIM is computed with `skimage.metrics.structural_similarity(..., data_range=1)`; the default window setting is used in the notebook.
- No external dataset or clinical validation is reported.

Install PyTorch and Torchvision using the official installation selector for the target operating system and CUDA runtime; the notebook-reported versions are recorded above for provenance, but a generic requirements install cannot guarantee a compatible CUDA wheel.
