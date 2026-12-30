# dr-screening
# Diabetic Retinopathy Referral Screening (learning project)
Flags retina images as referable (grade 2 or higher) using logistic regression on 64 × 64 pixels.

**Data:** RetinaMNIST (MedMNIST, CC BY 4.0), derived from DeepDRiD. Split: 1,080 train, 120 validation, 400 test.

**Method:** `C` chosen by validation AUC. Cut-off chosen for at least 85% validation sensitivity, then tested once.

| Metric | Test result (95% CI) |
|---|---|
| Sensitivity | 0.778 (0.717 to 0.833) |
| Specificity | 0.695 (0.635 to 0.754) |
| AUC | 0.828 (0.784 to 0.867) |

**Experiment:** CLAHE contrast enhancement gave no clear improvement (validation AUC 0.825 vs 0.818).

**Limitations:** low resolution, small validation set, no lesion locations, no external validation. Not for clinical use.

**Citation:** Yang et al., "MedMNIST v2", Scientific Data, 2023.
