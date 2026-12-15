# DSLR — Data Science & Logistic Regression

DSLR is a data science project focused on analysing student performance data and predicting Hogwarts House assignments using multiclass logistic regression.

The project implements the logistic regression algorithm from scratch using NumPy, covering data preprocessing, statistical analysis, exploratory data visualisation, model training and prediction.

## Features

### Exploratory Data Analysis

Several tools are provided to explore and understand the dataset:

- **Statistical description:** Calculate descriptive statistics, including mean, standard deviation, quartiles, minimum, maximum, range and interquartile range.
- **Histograms:** Compare the distributions of student grades across Hogwarts Houses.
- **Scatter plots:** Visualise feature distributions and relationships between student records.
- **Pair plots:** Generate pairwise feature visualisations to explore correlations and identify patterns between subjects.

### Logistic Regression

A multiclass logistic regression classifier is implemented from scratch using NumPy.

The implementation includes:

- Sigmoid activation function.
- One-vs-rest classification for four classes.
- Min-max feature normalisation.
- Training and testing dataset separation.
- Prediction and accuracy evaluation.
- Model parameter export and reuse.

Four gradient descent optimisation approaches are available:

| Algorithm | Description |
|---|---|
| Batch Gradient Descent | Updates parameters using the entire training dataset. |
| Mini-Batch Gradient Descent | Updates parameters using smaller batches of samples. |
| Stochastic Gradient Descent | Updates parameters using individual samples. |
| Momentum Gradient Descent | Uses momentum to adjust gradient updates. |

The trained model parameters are exported to a CSV file and reused during prediction.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (dataset splitting)

## Project Structure

```text
DSLR/
├── dataset_train.csv
├── dataset_test.csv
├── describe.py
├── histogram.py
├── pair_plot.py
├── scatter_plot.py
├── logreg_train.py
└── logreg_predict.py
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Tom-Ferr/DSLR.git
cd DSLR
```

Install the dependencies:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Usage

All commands should be executed from the project root.

### 1. Statistical Analysis

Generate descriptive statistics for a dataset:

```bash
python3 describe.py dataset_train.csv
```

### 2. Data Visualisation

Generate the different visualisations using the training dataset:

```bash
python3 histogram.py
python3 scatter_plot.py
python3 pair_plot.py
```

### 3. Model Training

Train the logistic regression model:

```bash
python3 logreg_train.py dataset_train.csv
```

Batch gradient descent is used by default.

Alternative optimisation methods can be selected:

```bash
python3 logreg_train.py dataset_train.csv --batch
python3 logreg_train.py dataset_train.csv --minibatch
python3 logreg_train.py dataset_train.csv --stochastic
python3 logreg_train.py dataset_train.csv --momentum
```

Training evaluates the model using a held-out test split and reports its classification accuracy.

The learned parameters are exported to `thetas.csv`.

### 4. Prediction

Use the trained model to classify students in the test dataset:

```bash
python3 logreg_predict.py dataset_test.csv thetas.csv
```

Predictions are exported to `houses.csv`.

## Learning Objectives

This project explores the fundamentals of data science and machine learning through practical implementation, with particular emphasis on:

- Exploratory data analysis and statistical interpretation.
- Data preprocessing and feature normalisation.
- Multiclass classification.
- Logistic regression and optimisation algorithms.
- Model evaluation and prediction.

---

**Project:** 42 School — DSLR (Data Science x Logistic Regression)
