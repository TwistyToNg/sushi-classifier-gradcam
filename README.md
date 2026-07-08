# Sushi Classifier With Grad-CAM

Computer vision project for classifying sushi images and explaining model decisions with Grad-CAM heatmaps.

The project compares several convolutional neural network architectures, fine-tunes transfer-learning models, and uses visual interpretation to inspect where the model focuses when predicting visually similar food classes.

## Target Classes

- Salmon
- Tamago
- California Roll
- Aburi / seared salmon

## What This Project Demonstrates

- Image dataset preparation from web-scraped sources
- Transfer learning with pretrained CNN backbones
- Fine-tuning and model comparison
- Confusion analysis for visually similar classes
- Grad-CAM visualization for interpretability

## Model Comparison

| Model | Accuracy | F1 Score | Notes |
| --- | ---: | ---: | --- |
| VGG16 | 88.2% | 0.88 | Best overall result after fine-tuning |
| Xception | 85.4% | 0.85 | Strong object focus in Grad-CAM review |
| ResNet50V2 | 79.4% | 0.79 | Baseline transfer-learning comparison |

## Visual Interpretability

Grad-CAM is used to inspect which image regions influence the prediction. This is especially useful for classes with overlapping visual cues, such as salmon vs. seared salmon.

![Grad-CAM sample](./assets/grad_cam_sample.jpg)

## Repository Structure

- `notebooks/` - model training, fine-tuning, and evaluation notebooks
- `assets/` - example images and Grad-CAM output
- `train_set/` - training image collection

## Tech Stack

- Python
- TensorFlow / Keras
- OpenCV
- Matplotlib / Seaborn
- Grad-CAM

## How To Review

1. Open the notebooks in `notebooks/`.
2. Start with the baseline CNN experiment.
3. Review the VGG16 fine-tuning notebook for the strongest model result.
4. Compare Grad-CAM outputs to understand model attention and failure modes.

## Status

Academic / portfolio project. The current repository is organized for review rather than packaged as a deployable web application.
