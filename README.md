# 🩺 Transfer Learning for Skin Lesion Classification

Deep learning has shown great promise in assisting dermatologists with early and accurate diagnosis of melanoma and other skin cancers.
This project explores the effectiveness of **transfer learning** using pre-trained convolutional neural networks (CNNs) to classify skin lesions from dermoscopic images.

---

## 🚀 Project Overview

* **Goal:** Evaluate whether pre-trained models can be fine-tuned for lesion classification while maintaining **explainability**.
* **Dataset:** [HAM10000 (Human Against Machine with 10,000 training images)](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)

  * Benign: 8061
  * Malignant: 1627
* **Approach:**

  * Data preprocessing (resizing, normalization, augmentation, balancing).
  * Transfer learning with **ResNet50**, **InceptionV3**, **VGG-16**, and **MobileNetV3**.
  * Metrics: Accuracy, Precision, Recall, F1-score.
  * Explainability via **Score-CAM** feature maps.

---

## ⚙️ Methods

1. **Preprocessing**

   * Train-test split (80/20)
   * Resampling for class balance
   * Data augmentation: random rotations (0–45°), horizontal flips

2. **Model Training**

   * Finetune output layer → 40 epochs, LR = 1e-4
   * Finetune full model → 10 epochs, LR = 1e-6

3. **Evaluation**

   * Accuracy, F1-score
   * Visual explanation with Score-CAM

---

## 📊 Results

| Model           | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) |
| --------------- | ------------ | ------------- | ---------- | ------------ |
| **VGG-16**      | 73.17        | 36.98         | 85.23      | 51.58        |
| **InceptionV3** | 78.02        | 36.39         | 41.54      | 38.79        |
| **MobileNetV3** | 76.47        | 40.00         | 80.61      | 53.47        |
| **ResNet50**    | **79.10**    | **43.40**     | **80.92**  | **56.50**    |

➡️ **ResNet50** achieved the best overall performance.

---

## 🔍 Explainability

* **Score-CAM heatmaps** highlighted regions aligned with clinical diagnostic features.
* Demonstrates potential to **enhance trust** among clinicians and patients.

---

## ✅ Strengths

* Multiple pre-trained models compared
* Fast & efficient implementation
* Explainable feature maps

## ⚠️ Limitations

* Limited & imbalanced dataset
* Variability across different skin cancer types
* Differences between ImageNet pre-training data and dermoscopic images

---

## 👥 Authors

**Mohammad Sadegh Fallahi**, Zhanna Osipova, Francisco Javier Ordoñez Araujo, Karan Khandekar, MohammadReza Toghyani
