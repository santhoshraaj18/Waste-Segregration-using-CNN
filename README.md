# Waste Material Segregation for Improved Waste Management

## 📌 Project Overview

This project implements an automated waste material segregation system using **Convolutional Neural Networks (CNNs)**. By accurately categorizing waste into distinct groups, the system aims to enhance recycling efficiency, minimize environmental pollution, and promote sustainable waste management practices.

### Key Goals:

* **Accurate Classification:** Categorize waste into 7 distinct types (Cardboard, Glass, Metal, Paper, Plastic, Food Waste, and Other).
* **Efficiency:** Support faster sorting to reduce landfill waste and optimize recycling workflows.
* **Sustainability:** Leverage deep learning to understand material properties for better environmental outcomes.

## 📊 Dataset Information

The model is trained on a comprehensive dataset of waste images. The classification categories include:

1. **Cardboard**
2. **Glass**
3. **Metal**
4. **Paper**
5. **Plastic**
6. **Food Waste** (Organic/Compostable)
7. **Other** (Non-organic indeterminate items)

## 🛠️ Tech Stack

* **Language:** Python
* **Deep Learning:** TensorFlow / Keras
* **Data Handling:** NumPy, Pandas, PIL
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Google Colab / Jupyter Notebook (GPU Accelerated)

## 🚀 Technical Workflow

1. **Pre-processing:** Images are resized to 128x128 pixels and converted to RGB format.
2. **Architecture:** A multi-layer CNN designed to extract spatial features and patterns from waste materials.
3. **Optimization:** Trained using modern deep learning practices to minimize loss and improve accuracy across diverse classes.
4. **Evaluation:** Performance is measured using accuracy metrics, confusion matrices, and detailed classification reports.

## 📈 Roadmap for Improvement

To transition this prototype into a production-ready system, the following technical enhancements are planned:

* **Transfer Learning:** Adopting pre-trained architectures like **ResNet50** or **EfficientNetB0** for superior feature extraction.
* **Advanced Augmentation:** Implementing color jittering and CutMix/MixUp techniques to improve robustness.
* **Dataset Expansion:** Increasing diversity in the 'Other' category to reduce misclassification with organic waste.

## 👥 Project Members

* **Santhosh Raaj G**
* **Sushrita Chakraborty**
* **Anand Sathyan**

---
