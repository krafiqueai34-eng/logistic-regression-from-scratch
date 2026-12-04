# logistic-regression-from-scratch
Logistic regression implemented from scratch using NumPy, including gradient descent, backpropagation, numerical stability, model evaluation, and comparison with Scikit-learn.
# Logistic Regression from Scratch

## Project Overview

An implementation of binary logistic regression from scratch using Python and NumPy, designed to develop a practical understanding of the mathematical foundations of machine learning and neural networks.

The project uses a synthetic diabetes classification dataset with glucose and BMI as input features.

## Objectives

- Implement logistic regression without relying on machine learning libraries for model training.
- Understand forward propagation and backpropagation.
- Implement gradient descent and binary cross-entropy.
- Investigate numerical stability and learning rate optimization.
- Compare the custom implementation with Scikit-learn.
- Evaluate model generalization on unseen data.

## Technical Implementation

- Feature standardization
- Weight and bias initialization
- Sigmoid activation function
- Binary cross-entropy loss
- Gradient descent optimization
- Probability clipping for numerical stability(epsilon)
- Decision boundary visualization
- Object-oriented model implementation

## Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Performance

| Metric                |   Result |
| --------------------- | -------: |
| Initial training loss | 0.693147 |
| Final training loss   | 0.157613 |
| Training accuracy     |     100% |
| Test accuracy         |   66.67% |
| Training precision    |     100% |
| Training recall       |     100% |
| Training specificity  |     100% |
| Training F1-score     |      1.0 |

Baseline configuration: learning rate = 0.1, iterations = 100.

## Learning Rate Experiment

| Learning Rate | Final Training Loss |
| ------------- | ------------------: |
| 0.001         |            0.657167 |
| 0.01          |            0.449743 |
| 0.1           |            0.157613 |
| 0.5           |            0.066265 |
| 1.0           |            0.042793 |
| 2.0           |            0.026041 |
| 5.0           |            0.012048 |
| 10.0          |            0.005792 |

Higher learning rates initially produced numerical instability. Probability clipping was implemented to prevent logarithmic calculations involving zero.

## Key Findings

- High training accuracy does not guarantee good generalization.
- Learning rate significantly affects optimization.
- Numerical stability is essential when implementing machine learning algorithms.
- Representative training data is critical for reliable predictions.
- Regularization influences learned parameters and prediction confidence.

## Repository Structure

- `logistic_regression.ipynb` — Complete implementation and experiments.
- `README.md` — Project documentation.
- `requirements.txt` — Python dependencies.

## Limitations

The project uses eight synthetic training examples and six synthetic test examples. Therefore, the reported results cannot establish real-world clinical performance.

This project is intended exclusively for educational purposes and is not a clinically validated diagnostic system.

## Future Development

Extend the mathematical and computational foundations developed in this project to multilayer neural networks, deep learning frameworks, and production machine learning systems.
