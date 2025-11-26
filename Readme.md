
# 🩻 MediScan AI: Deep Learning Pneumonia Detection

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.12%2B-orange)
![Deep Learning](https://img.shields.io/badge/Skill-Deep%20Learning-red)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
**MediScan AI** is a deep learning computer vision system designed to assist medical professionals by automatically detecting **Pneumonia** from chest X-ray images.

Built with **TensorFlow** and **Keras**, this project utilizes a custom **Convolutional Neural Network (CNN)** architecture. It addresses common challenges in medical image analysis—such as limited data and overfitting—by implementing advanced regularization techniques like **Batch Normalization**, **Dropout**, and dynamic **Data Augmentation**.

## 🚀 Key Features
* **High Accuracy:** Achieved **94% classification accuracy** on the test set.
* **Robust Preprocessing:** Implemented real-time data augmentation (zoom, shear, rotation) to improve model generalization.
* **Optimized Architecture:** Uses a 4-block CNN structure with Batch Normalization to accelerate training convergence.
* **Overfitting Control:** Strategic use of Dropout layers (0.5) to ensure the model learns robust features.

## 🛠️ Tech Stack
* **Core Framework:** Python, TensorFlow, Keras
* **Data Manipulation:** NumPy, Pandas
* **Image Processing:** OpenCV, Keras Preprocessing
* **Visualization:** Matplotlib (for training curves and confusion matrices)

## 📊 Model Performance
The model was trained for 20 epochs. Below are the performance metrics:

* **Training Accuracy:** ~95%
* **Validation Accuracy:** ~94%
* **Loss:** Converged significantly after 10 epochs.

> *[Insert Screenshot of your Training vs Validation Accuracy Graph here]*
> *(Save your plot from the notebook as `accuracy_plot.png` in an `images/` folder and link it like this: `![Accuracy Graph](images/accuracy_plot.png)`)*

## 🧠 Neural Network Architecture
The solution implements a Sequential CNN with the following structure:
1.  **Input Layer:** 128x128x3 (RGB Images)
2.  **Convolutional Blocks (x4):**
    * Conv2D (ReLU Activation)
    * Batch Normalization
    * MaxPooling2D
3.  **Classifier Head:**
    * Flatten Layer
    * Dense Layer (512 units, ReLU) + Dropout (0.5)
    * Dense Layer (256 units, ReLU) + Dropout (0.5)
    * **Output Layer:** Softmax (2 classes: Normal, Pneumonia)

## 💻 Installation & Usage

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/MediScan-AI.git](https://github.com/your-username/MediScan-AI.git)
cd MediScan-AI
````

### 2\. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3\. Dataset Setup

Download the **Chest X-Ray Images (Pneumonia)** dataset (e.g., from Kaggle) and organize it as follows:

```text
dataset/
    train/
        NORMAL/
        PNEUMONIA/
    test/
        NORMAL/
        PNEUMONIA/
```

### 4\. Run the Training

Open the Jupyter Notebook and run all cells:

```bash
jupyter notebook MediScan.ipynb
```

## 🔮 Future Improvements

  * Implement Transfer Learning using **ResNet50** or **VGG16** for potentially higher accuracy.
  * Deploy the model as a web app using **Streamlit** or **Flask**.
  * Add Grad-CAM visualization to show heatmaps of *where* the model is looking in the lung X-rays.

## 📝 License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).