# Probabilistic graphical models

| Homework | Question |
| --- | --- |
| [1. Generative and discriminative classification](hw1/classification.ipynb) | How does the geometry of two classes affect the test error of LDA, QDA, logistic regression, and least squares? |
| [2. Mixture models and exact inference](hw2/mixtures_and_exact_inference.ipynb) | Can clustering recover known groups? How do sum-product messages give exact probabilities on a chain or an Ising strip? |
| [3. Bayesian probit regression](hw3/bayesian_probit.ipynb) | How closely do Gibbs sampling and mean-field inference agree on credit-risk predictions and coefficient uncertainty? |

## Running the notebooks

From the project directory, create a Python 3.14 environment and start JupyterLab.

```sh
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook and run its cells in order. HW1 generates synthetic data. HW2 uses synthetic rings and the Iris dataset bundled with scikit-learn. HW3 downloads the numeric German Credit dataset from UCI. For offline use, place `german.data-numeric` beside the HW3 notebook. [German Credit dataset](https://doi.org/10.24432/C5NC77)
