# Sushi Classification & Interpretability with Grad-CAM

A Deep Learning project focused on classifying diverse sushi types using Convolutional Neural Networks (CNN) and enhancing model transparency through Grad-CAM heatmap analysis.

## 🍱 Project Overview
The objective is to classify four distinct types of sushi with high precision, addressing the challenge of visual similarity between classes (e.g., Salmon vs. Aburi).

**Target Classes:**
- Salmon
- Tamago (Egg)
- California Roll
- Aburi (Seared Salmon)

## 🚀 Key Features
- **Multi-Model Comparison:** Evaluated VGG16, ResNet50v2, and Xception architectures.
- **Fine-Tuning:** Implemented custom top-layers and unfreezing strategies to optimize pre-trained models.
- **Explainable AI (XAI):** Used **Grad-CAM** to visualize focus areas, identifying why models misclassified specific items (e.g., focusing on fish texture instead of sear marks).
- **Automated Data Pipeline:** Web scraped images from 4 different search engines to build a robust dataset.

## 📊 Performance Metrics

| Model | Accuracy | F1-Score | Note |
| :--- | :--- | :--- | :--- |
| **VGG-16** | **88.2%** | **0.88** | Best overall accuracy after fine-tuning. |
| **Xception** | 85.4% | 0.85 | Most consistent focus on the object (Grad-CAM). |
| **ResNet50v2** | 79.4% | 0.79 | Baseline performance. |

## 🔍 Visual Analysis (Grad-CAM)
![Grad-CAM Sample](./assets/grad_cam_sample.jpg)
*Sample heatmap showing where the model "looks" to make its prediction.*

## 🛠️ Tech Stack
- **Frameworks:** TensorFlow / Keras
- **Visualization:** Matplotlib, Seaborn, OpenCV
- **Tools:** Grad-CAM, Data Augmentation, Web Scraping

## 📖 How to Run
1. Navigate to `notebooks/`.
2. Run `01_CNN_Baseline.ipynb` for the initial experiments.
3. Run `02_VGG16_FineTuning.ipynb` for the best-performing model results.
