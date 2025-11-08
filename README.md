# BreastCancer-Thermograms
Breast cancer remains one of the most prevalent malignancies worldwide, and its early detection significantly enhances survival rates. Conventional screening modalities such as mammography and ultrasound, while effective, are often costly, invasive, and less accessible in resource-limited regions.

Infrared (IR) thermography offers a non-invasive, radiation-free, and patient-friendly alternative for breast cancer screening by capturing surface temperature variations associated with underlying physiological changes such as angiogenesis, inflammation, and abnormal metabolic activity.

The proposed project focuses on the development of a computer-aided quantitative diagnostic tool that utilizes breast thermograms to identify potential cancerous regions and compute a Thermal Index, a standardized parameter representing the degree of thermal abnormality. This index is formulated through automated feature extraction and machine learning techniques, leading to robust and objective cancer risk assessment.

## Workflow Overview:

# Data Acquisition:
Thermogram datasets are collected from open-source databases (e.g., DMR-IR) containing multiple breast views — frontal, oblique left, and oblique right — categorized as Normal and Abnormal cases.

# Preprocessing:
Images are resized, normalized, and denoised using Gaussian filters. Segmentation is performed (via Otsu’s thresholding) to isolate the breast region and eliminate background noise, ensuring uniform temperature analysis.

# Feature Extraction:
Critical thermal and texture descriptors are extracted, including:
Mean temperature (MT)
Maximum temperature (Tmax)
Temperature asymmetry (ΔT between left and right breasts)
Hotspot ratio (pixels exceeding threshold)
HOG (Histogram of Oriented Gradients) features for spatial heat pattern representation.

# Feature Selection:
A t-test statistical approach is used to identify features exhibiting significant differences between Normal and Abnormal classes, ensuring only the most discriminative variables are retained.

# Dimensionality Reduction:
Kernel Locality Preserving Projection (KLPP) is employed to reduce the high-dimensional feature space while preserving the intrinsic geometric and neighborhood relationships of the data.

# Classification:
Selected features are fed into a Support Vector Machine (SVM) classifier with an RBF kernel to achieve binary classification of thermograms as Normal or Abnormal.

# Thermal Index Development:
The extracted features are quantitatively combined to compute the Breast Cancer Risk Index (BCRI), which numerically represents the likelihood of malignancy.

# Performance Evaluation:
The system is evaluated based on Accuracy, Sensitivity (True Positive Rate), and Specificity (True Negative Rate). The BCRI distribution and classification outcomes are analyzed to assess diagnostic reliability.

# Outcome
The outcome of this project is a computer-aided diagnostic (CAD) system that integrates image processing and AI-driven analytics to provide:
A quantitative thermal index (BCRI) indicating breast abnormality severity.
Automated classification of thermograms into Normal and Abnormal categories.
A potential framework for early-stage, non-invasive breast cancer screening adaptable for real-world healthcare environments.

# Innovation and Significance
This work bridges the research gap identified in prior studies (notably those by Prof. Raghavendra Acharya et al.), where thermography lacked a standardized thermal grading metric. The proposed BCRI introduces a consistent, quantitative measure, enhancing the interpretability and clinical applicability of thermographic diagnostics.
