
#  Handwritten Digit Recognition with Convolutional Neural Network (CNN)

A deep learning project implementing a **Convolutional Neural Network (CNN)** using **TensorFlow** and **Keras** to recognize handwritten digits from the **MNIST dataset**.  
This model demonstrates end-to-end workflow including data preprocessing, model training, validation, evaluation, and visualization of predictions.

---

##  Overview
The project builds and trains a CNN to classify handwritten digits (0–9) from grayscale 28×28 images.  
It achieves **99.02% test accuracy** with low validation loss and minimal overfitting, validated through confusion matrix, classification report, and misclassified sample visualization.

---

##  Model Architecture
| Layer (type) | Output Shape | Parameters |
|---------------|---------------|-------------|
| Conv2D (32 filters, 3×3) | (26, 26, 32) | 320 |
| MaxPooling2D | (13, 13, 32) | 0 |
| Conv2D (64 filters, 3×3) | (11, 11, 64) | 18,496 |
| MaxPooling2D | (5, 5, 64) | 0 |
| Flatten | (1600) | 0 |
| Dropout (0.5) | (1600) | 0 |
| Dense (Softmax, 10 classes) | (10) | 16,010 |

**Total Trainable Parameters:** 34,826  
**Non-trainable Parameters:** 0

---

##  Training Details
- **Dataset:** MNIST (60,000 training, 10,000 test images)
- **Optimizer:** Adam  
- **Loss Function:** Categorical Crossentropy  
- **Batch Size:** 128  
- **Epochs:** 15  
- **Learning Rate:** 1e-3  
- **Validation Split:** 10%

---

##  Performance Metrics
| Metric | Score |
|--------|--------|
| **Training Accuracy** | 98.91% |
| **Validation Accuracy** | 99.23% |
| **Test Accuracy** | 99.02% |
| **Test Loss** | 0.0280 |
| **Total Misclassified Samples** | 98 / 10,000 |

---

##  Results & Visualizations

### 🔹 1. Training Progress (Accuracy & Loss)
![Training Curves](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure1%20.png)

---

### 🔹 2. Model Performance Summary
![Model Summary](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure%202.png)

---

### 🔹 3. Confusion Matrix
![Confusion Matrix](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure%203.png)

---

### 🔹 4. Classification Report
![Classification Report](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure%204.png)

---

### 🔹 5. Misclassified Samples
![Misclassified Digits](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure%205.png)

---

### 🔹 6. Final Model Summary Table
![Layer Summary Table](https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-/blob/7b768799dfa0f48548528b1581733eb3949615a7/neural%20network/figure%206.png)

---

##  Key Insights
- The CNN quickly converged within 3–4 epochs, showing strong generalization.
- Validation accuracy remained slightly higher than training accuracy — no overfitting observed.
- Misclassifications are mostly visually ambiguous digits (e.g., 3 vs 5, 4 vs 9).

---

##  How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/pratik001010/Handwritten-Digit-Recognition-with-Convolutional-Neural-Network-CNN-.git
