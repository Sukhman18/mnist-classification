# MNIST digit classification

compared two approaches on the classic handwritten digits dataset from sklearn.

## what's here

- **svm-classifier.ipynb** — support vector machine with hyperparameter tuning, confusion matrix, and accuracy metrics
- **neural-network.ipynb** — multi-layer perceptron (MLPClassifier) for comparison against the SVM approach

## setup

```bash
pip install scikit-learn numpy matplotlib pandas jupyter
jupyter notebook
```

## dataset

using sklearn's built-in `load_digits()` — 8x8 pixel images of handwritten digits 0-9

---

*part of my big data & AI post-grad coursework*
