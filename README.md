# COVID-19 Chest X-Ray Classification and Infection Segmentation

A deep learning project for analyzing chest X-ray images through two complementary computer vision tasks: image classification and infection-region segmentation.

The classification model predicts whether an X-ray image belongs to one of three categories: **COVID-19**, **Normal**, or **Pneumonia**. The segmentation model generates a pixel-level mask to estimate the COVID-19 infection regions annotated in the image.

## Project Overview

This project was developed to explore how deep learning can be applied to medical image analysis. It contains two separate model branches, each designed for a different task:

- **Image classification:** predicts a single category for the entire chest X-ray image.
- **Image segmentation:** predicts a mask showing the image regions associated with infection annotations.

The two branches use different datasets and are trained and evaluated separately. The classification model identifies the overall image category, while the segmentation model provides a spatial prediction of the annotated regions.

## Models

### Classification

The classification branch uses an **Ultralytics YOLO26n classification model** to classify chest X-ray images into:

- COVID-19
- Normal
- Pneumonia

The model achieved **94.85% accuracy** in the project evaluation.

### Segmentation

The segmentation branch uses a **U-Net model** to generate a binary mask of COVID-19 infection regions. It was trained and evaluated using paired chest X-ray images and their corresponding masks from the **QaTa-COV19-v2** dataset.

The model achieved a **Dice score of 72.25%** on the test set.

## Methodology

The project workflow includes the following stages:

1. Organizing the image datasets and labels.
2. Preparing the classification data in a folder structure supported by the training workflow.
3. Creating training, validation, and test splits for classification.
4. Matching chest X-ray images with their corresponding segmentation masks.
5. Resizing and preprocessing the segmentation images and masks.
6. Training the classification and segmentation models separately.
7. Evaluating model performance using accuracy for classification and Dice score for segmentation.
8. Reviewing visual predictions to examine areas of agreement, under-segmentation, and over-segmentation.

For segmentation, images and masks are processed as **224 × 224 single-channel inputs**. Images are normalized to the range **[0, 1]**, and masks are binarized before training.

## Dataset Information

### Classification Dataset

The classification dataset is organized into three image classes: COVID-19, Normal, and Pneumonia. A separate test split was created by reserving 15% of the original training images from each class.

### Segmentation Dataset

The segmentation branch uses paired chest X-ray images and infection masks from QaTa-COV19-v2. The project notebook verifies image-mask pairs before training and separates the available training pairs into training and validation sets.

## Evaluation

| Task | Model | Metric | Result |
|---|---|---|---:|
| Image classification | YOLO26n classification | Accuracy | **94.85%** |
| Infection-region segmentation | U-Net | Dice score | **72.25%** |

Accuracy and Dice score measure different aspects of the project. Accuracy measures the proportion of correctly classified X-ray images, while the Dice score measures the overlap between the predicted segmentation mask and the reference mask.

Visual inspection of segmentation predictions showed variation between cases. Some predicted masks closely followed the reference annotations, while other cases included missed regions or predicted regions beyond the reference mask.

## Repository Contents

- Google Colab notebook for dataset preparation, model training, and evaluation.
- Classification workflow for the COVID-19, Normal, and Pneumonia categories.
- Segmentation workflow for preparing image-mask pairs and training the U-Net model.
- Evaluation code and visualizations of segmentation predictions.

## Running the Project

The project notebook is designed to run in **Google Colab**. Before running it, place the datasets in the expected Google Drive locations and update the paths in the notebook if needed.

Run the notebook cells in order to prepare the datasets, train the models, evaluate the results, and generate prediction visualizations.

## Limitations

This project is an academic prototype developed for educational and research purposes. The classification and segmentation models use separate datasets and should be interpreted as separate experiments. The predicted labels and masks represent model outputs and are not clinical diagnoses.

## Acknowledgements

Thank you to my wonderful team for your collaboration, dedication, and hard work throughout this project.

---

**Keywords:** Chest X-Ray, COVID-19, Image Classification, Image Segmentation, YOLO26n, U-Net, Deep Learning, Computer Vision, Medical Image Analysis
