# Project Report

## 1. Objective

This study investigates the effect of Rician noise on brain tumour MRI classification and compares classifier-side noise augmentation with conventional and task-driven image restoration. The task is three-class classification: meningioma, glioma, and pituitary.

## 2. Dataset

The Cheng Brain Tumour MRI Dataset (Figshare Version 5) contains 3,064 contrast-enhanced T1-weighted MRI images from 233 patients. The recorded class counts are 708 meningioma, 1,426 glioma, and 930 pituitary images.

The patient-wise split recorded in the notebook is:

| Split | Patients | Images |
|---|---:|---:|
| Train | 163 | 2,150 |
| Validation | 23 | 316 |
| Test | 47 | 598 |

No patient overlap between the partitions was reported by the executed notebook. The test split class counts are 159 meningioma, 280 glioma, and 159 pituitary images.

## 3. Preprocessing and noise

Images were resized to 224 × 224 and normalized per image to [0, 1]. Rician noise was generated as:

\[
y = \sqrt{(x+n_1)^2+n_2^2}, \quad n_1,n_2 \sim \mathcal{N}(0,\sigma^2)
\]

The evaluated noise standard deviations were σ = 0.05, 0.10, 0.15, and 0.20. The generated noisy images were clipped to [0, 1].

## 4. Classification pipelines

- **Clean ResNet50 (Noisy):** ResNet50 trained on clean MRI and evaluated directly on noisy test inputs.
- **Noise-augmented ResNet50:** ResNet50 trained using noise-augmented MRI inputs.
- **Conventional DnCNN + ResNet50:** DnCNN restoration followed by the clean-trained ResNet50.
- **Task-driven DnCNN + ResNet50:** DnCNN initialized from the conventional denoiser and optimized with a combined classification and reconstruction objective. The classifier is frozen, while gradients are propagated through it to the denoiser.

The task-driven objective is:

\[
\mathcal{L} = \mathcal{L}_{CE} + \lambda \mathcal{L}_{MSE}, \quad \lambda=10
\]

The notebook records a best task-driven validation Macro-F1 of 0.8685 at epoch 7 and validation accuracy of 0.8766.

## 5. Classification results

The complete table, including Accuracy, Macro Precision, Macro Recall, and Macro-F1, is in `results/tables/classification_test_results.csv`.

Main observations:
- The clean-trained classifier deteriorates under Rician noise.
- Noise augmentation remains robust across the four tested noise levels.
- Task-driven DnCNN improves Macro-F1 relative to conventional DnCNN at every tested noise level.
- Task-driven DnCNN slightly exceeds noise augmentation at σ = 0.05 (Macro-F1 0.8798 vs. 0.8776).
- Noise augmentation performs better than task-driven denoising at σ = 0.10, 0.15, and 0.20.

## 6. Restoration results

A 50-image test subset was evaluated at σ = 0.10. The recorded averages are:

| Method | Mean PSNR (dB) | Mean SSIM |
|---|---:|---:|
| BM3D | 20.5024 | 0.4475 |
| Conventional DnCNN | 30.5667 | 0.7238 |
| Task-driven DnCNN | 26.1900 | 0.4465 |

Conventional DnCNN achieved the best PSNR and SSIM. Task-driven DnCNN had lower pixel-level restoration metrics, while its downstream classification Macro-F1 was substantially higher than that of conventional DnCNN.

## 7. Interpretability

Grad-CAM was generated from the clean-trained ResNet50 using `model.layer4[-1]` as the target layer. It provides qualitative visualization of class-relevant activations. It is not a tumour segmentation mask and does not establish precise tumour localization.

## 8. Limitations

- One public dataset and one patient-wise split were used.
- There is no external validation, repeated-seed analysis, confidence interval, or significance test.
- Restoration metrics are reported for 50 test images at one noise level.
- BM3D configuration and any Rician bias correction/variance stabilization should be described only as implemented in the notebook.
- This is a 2D slice classification study and has not been clinically validated.

## 9. Conclusion

Rician noise substantially affects a clean-trained ResNet50. Noise augmentation is the strongest overall classification strategy in the tested conditions. Task-driven DnCNN consistently improves classification Macro-F1 over conventional DnCNN and narrowly exceeds noise augmentation at the lowest tested noise level, but does not outperform noise augmentation at higher noise levels. Conventional DnCNN yields the best restoration PSNR and SSIM in the 50-image comparison.
