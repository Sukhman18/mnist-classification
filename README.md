# MNIST digit classification

single notebook comparing two approaches on handwritten digit recognition.

## what's inside

**mnist-classification.ipynb** walks through:
- data exploration and visualization
- SVM with RBF kernel + hyperparameter tuning
- multi-layer perceptron neural network
- side-by-side accuracy comparison and confusion matrices
- error analysis — which digits each model struggles with

the neural net usually edges out the SVM, but both perform well on this clean dataset.

## run it

```bash
pip install scikit-learn numpy matplotlib jupyter
jupyter notebook mnist-classification.ipynb
```

## dataset

sklearn's built-in `load_digits()` — 8×8 pixel grayscale images of handwritten digits 0-9.

---

*built during my post-grad data analytics coursework*
