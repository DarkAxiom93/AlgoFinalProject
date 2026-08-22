# AlgoFinalProject

Classical image analysis project for chest X-ray classification.

## Research task

Binary classification:

- Positive: Lung Opacity and/or Consolidation
- Negative: No finding

## Dataset

- 15,000 training images
- 3,000 test images
- Research subset:
  - 1,000 Positive
  - 1,000 Negative

## Methods

- CLAHE preprocessing
- Sobel edge detection
- Laplacian edge detection
- Canny edge detection
- Left-right symmetry analysis
- GLCM texture analysis
- LBP texture analysis
- PCA
- Logistic Regression

## Environment

Create the Conda environment using:

```bash
conda env create -f environment.yml