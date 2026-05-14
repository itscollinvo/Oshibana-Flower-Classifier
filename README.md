# 🌸 Iris Neural Network Compression

A machine learning project focused on neural network compression and optimization using the Iris dataset and PyTorch. This project explores techniques such as weight pruning and FP16 quantization to reduce model size while maintaining strong classification accuracy.

## 📌 Overview

This project uses the classic Iris dataset to train a neural network capable of classifying iris flower species based on sepal and petal measurements.

The primary focus of the project was not just classification performance, but also model optimization through neural network compression techniques.

### Key Results
- Achieved **93% classification accuracy**
- Reduced model size by approximately **9%**
- Applied:
  - Weight pruning
  - FP16 (float16) quantization
  - Performance evaluation and visualization

---

## 🛠️ Technologies Used

- Python
- PyTorch
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 📂 Dataset

This project uses the Iris dataset:

[Iris Dataset CSV](https://gist.githubusercontent.com/curran/a08a1080b88344b0c8a7/raw/0e7a9b0a5d22642a06d3d5b9bcbad9890c8ee534/iris.csv?utm_source=chatgpt.com)

Features include:
- Sepal length
- Sepal width
- Petal length
- Petal width

Target classes:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

---

## ⚙️ Features

- Neural network classification using PyTorch
- Model compression with `torch.nn.utils.prune`
- FP16 quantization for reduced memory usage
- Training and validation analysis
- Accuracy comparison before and after compression
- Data visualization in Google Colab

---

## 📊 Model Compression

This project investigates lightweight AI deployment by applying neural network optimization techniques.

### Weight Pruning
Removed less significant neural network weights to reduce overall model complexity and storage requirements.

### FP16 Quantization
Converted model parameters from 32-bit floating point precision to 16-bit floating point precision to reduce memory usage and improve efficiency.

---

## 📈 Results

| Metric | Before Compression | After Compression |
|---|---|---|
| Model Size | 3.84 MB | 3.50 MB |
| Accuracy | 93% | 93% |

The compressed model maintained strong predictive performance while reducing storage requirements.

---

## 🚀 Running the Project

### Clone the Repository
```bash
git clone https://github.com/itscollinvo/iris-neural-network-compression.git
cd iris-neural-network-compression
