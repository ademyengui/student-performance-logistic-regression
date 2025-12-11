# 📊 Student Performance Analysis with Logistic Regression

A comprehensive implementation of logistic regression from scratch to predict student academic performance, comparing gradient descent and Newton's method optimization algorithms.

## 🎯 Project Overview

This project analyzes the UCI Student Performance dataset to predict whether students will pass (grade > 10) based on their study time. The implementation includes:

- **Custom logistic regression** built from scratch (no sklearn for the core algorithm)
- **Two optimization methods**: Gradient Descent vs Newton's Method
- **Complete statistical analysis**: confidence intervals, odds ratios, and model evaluation
- **Comprehensive visualizations**: convergence plots, probability curves, and performance metrics

## 📈 Key Features

### Implementation
- ✅ Sigmoid function with numerical stability
- ✅ Log-likelihood computation
- ✅ Gradient descent with configurable learning rate
- ✅ Newton's method with Hessian matrix
- ✅ Prediction and probability estimation

### Analysis
- 📊 Train/test split (50/50) with stratification
- 📊 Feature normalization for better convergence
- 📊 Convergence visualization for both methods
- 📊 95% confidence intervals for coefficients
- 📊 Model evaluation (accuracy, precision, recall, AUC-ROC)

### Visualizations
- 📉 Log-likelihood convergence comparison
- 📉 Gradient norm decay (log scale)
- 📉 Parameter convergence trajectories
- 📉 Fitted logistic curve over raw data
- 📉 Confusion matrices

## 🚀 Quick Start

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn scikit-learn statsmodels
```

### Running the Analysis
1. Clone this repository
2. Ensure `student-mat.csv` is in the project directory
3. Run the notebook: `students.ipynb`

## 📊 Dataset

**Source**: UCI Machine Learning Repository - Student Performance Dataset  
**Target Variable**: Pass/Fail (1 if final grade G3 > 10, else 0)  
**Predictor**: Study time (1: <2h, 2: 2-5h, 3: 5-10h, 4: >10h)  
**Samples**: 395 students

## 🔍 Results

### Model Coefficients
| Method | β₀ (Intercept) | β₁ (Study Time) | Iterations |
|--------|----------------|-----------------|------------|
| Gradient Descent | ~0.50 | ~0.29 | ~300 |
| Newton's Method | ~0.50 | ~0.29 | 5 |
| Statsmodels | ~0.50 | ~0.29 | - |

### Key Findings
- **Study time positively correlates with passing** (β₁ > 0, p < 0.05)
- **Newton's method converges ~60x faster** than gradient descent
- **Odds ratio**: Each study time level increases passing odds by ~1.4x
- **Test accuracy**: ~67% (better than baseline 53%)

### Probability of Passing by Study Time
- <2h: ~58%
- 2-5h: ~68%
- 5-10h: ~77%
- >10h: ~83%

## 📁 Project Structure

```
student-performance/
├── students.ipynb          # Main analysis notebook
├── student-mat.csv         # Dataset
├── logistic_results.csv    # Saved model results
└── README.md              # This file
```

## 🛠️ Technical Details

### Gradient Descent
- Learning rate: η = 0.1
- Convergence criterion: ||∇ℓ|| < 10⁻⁶
- Typical iterations: ~300

### Newton's Method
- Uses Hessian matrix for second-order optimization
- Faster convergence (quadratic vs linear)
- Typical iterations: 5-10

### Numerical Stability
- Clipping for sigmoid function to prevent overflow
- Small epsilon (10⁻¹⁵) for log probability bounds
- Hessian regularization (10⁻⁸ · I) for numerical stability

## 📚 Mathematical Background

The logistic regression model:
```
logit(p) = β₀ + β₁ × studytime
p(pass) = 1 / (1 + e^(-logit(p)))
```

Optimization objective: Maximize log-likelihood
```
ℓ(β) = Σ[yᵢ log(pᵢ) + (1-yᵢ) log(1-pᵢ)]
```

## 🎓 Learning Outcomes

This project demonstrates:
- Understanding of maximum likelihood estimation
- Implementation of optimization algorithms from scratch
- Statistical inference (confidence intervals, hypothesis testing)
- Model evaluation and interpretation
- Data visualization best practices

## 📝 References

- UCI Student Performance Dataset: [Link](https://archive.ics.uci.edu/ml/datasets/Student+Performance)
- Logistic Regression: Bishop, Pattern Recognition and Machine Learning
- Optimization: Nocedal & Wright, Numerical Optimization

## 👤 Author

**Adem**  
*Data Science & Machine Learning*

## 📄 License

This project is open source and available for educational purposes.

---

⭐ If you find this project helpful, please consider giving it a star!
