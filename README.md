# Handwritten Digit Recognition using Neural Networks

## 📋 Project Overview
This project implements a pattern recognition system that classifies handwritten digits (0-9) using the MNIST dataset. It demonstrates fundamental deep learning concepts including neural network architecture, training, and evaluation.

## 🎯 Learning Objectives
- Understand image-based pattern recognition
- Implement a neural network from scratch using TensorFlow/Keras
- Learn data preprocessing and normalization techniques
- Evaluate model performance using confusion matrices and metrics
- Visualize predictions and misclassifications

## 🧠 Theoretical Background

### Pattern Recognition
Pattern recognition is the automated recognition of patterns and regularities in data. In this project, we recognize handwritten digits by:
1. **Feature Extraction**: Converting 28x28 pixel images into numerical features
2. **Learning**: Training a neural network to map features to digit labels
3. **Classification**: Predicting the digit from unseen images

### Neural Network Architecture
We use a **Feedforward Neural Network** with:
- **Input Layer**: 784 neurons (28×28 flattened pixels)
- **Hidden Layers**: Dense layers with ReLU activation for non-linearity
- **Output Layer**: 10 neurons with Softmax activation (probability distribution over 10 classes)

### Key Concepts
- **Normalization**: Scaling pixel values from [0, 255] to [0, 1] for faster convergence
- **One-Hot Encoding**: Converting labels to categorical format
- **Backpropagation**: Algorithm for updating weights during training
- **Cross-Entropy Loss**: Measures difference between predicted and actual distributions
- **Dropout**: Regularization technique to prevent overfitting

## 🛠️ Technologies Used
- Python 3.8+
- TensorFlow/Keras
- NumPy
- Matplotlib
- Seaborn
- scikit-learn

## 📦 Installation

### Prerequisites
```bash
# Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Install Dependencies
```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn jupyter
```

## 🚀 Running the Project

### In VSCode with Jupyter Extension
1. Install the Jupyter extension in VSCode
2. Open `handwritten_digit_recognition.ipynb`
3. Select Python kernel
4. Run cells sequentially (Shift + Enter)

### In Jupyter Notebook
```bash
jupyter notebook handwritten_digit_recognition.ipynb
```

## 📊 Project Structure
```
handwritten-digit-recognition/
│
├── handwritten_digit_recognition.ipynb  # Main notebook
├── README.md                             # This file
├── requirements.txt                      # Dependencies
└── outputs/                              # Generated visualizations (created on run)
```

## 📈 Expected Results
- **Training Accuracy**: ~98-99%
- **Test Accuracy**: ~97-98%
- **Training Time**: 2-5 minutes on CPU
- **Model Size**: ~1-2 MB

## 🔍 What You'll Learn
1. **Data Handling**: Loading and preprocessing image data
2. **Model Building**: Creating neural network architectures
3. **Training Process**: Understanding epochs, batches, and optimization
4. **Evaluation**: Using confusion matrices and classification reports
5. **Visualization**: Plotting training curves and predictions

## 📝 Key Findings
- Simple neural networks achieve high accuracy on MNIST
- Normalization significantly improves training speed
- Dropout helps prevent overfitting
- Most misclassifications occur between similar-looking digits (e.g., 4 and 9)

## 🤝 Contributions
**Author**: Winston Narada Kusumahadi
**Date**: December 2025

### My Contributions:
- Implemented complete neural network architecture from scratch
- Created comprehensive data visualization pipeline
- Developed evaluation metrics and confusion matrix analysis
- Added detailed documentation and theoretical explanations
- Designed modular code structure for easy understanding

## 📚 References
- LeCun, Y., Cortes, C., & Burges, C. (1998). MNIST handwritten digit database
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning
- TensorFlow Documentation: https://www.tensorflow.org/

## 📄 License
This project is created for educational purposes.

## 🐛 Troubleshooting

### Common Issues
1. **TensorFlow Installation Error**: Use `pip install tensorflow-cpu` for CPU-only version
2. **Kernel Not Found**: Ensure Jupyter is installed in the same environment
3. **Memory Error**: Reduce batch size in training configuration

## 💡 Future Enhancements
- Implement Convolutional Neural Networks (CNN) for better accuracy
- Add real-time digit drawing interface
- Deploy model as web application
- Experiment with data augmentation techniques

---
⭐ If you find this project helpful, please consider giving it a star!