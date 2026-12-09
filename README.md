# Binary-Classification-with-Neural-Networks-on-the-Census-Income-Dataset
# Census Income Classification using PyTorch

## Project Overview

This project implements a binary classification model using PyTorch to predict whether an individual earns more than $50,000 annually based on census information.

The model uses categorical embeddings and batch normalization to process tabular data and classify income levels.

## Dataset

- Dataset: Census Income Dataset
- File: `income.csv`
- Total records: 30,000
- Training records: 25,000
- Testing records: 5,000

Place the dataset inside the `data/` directory:

```text
data/income.csv
```

## Model Architecture

The neural network includes:

- Embedding layers for categorical features
- Batch normalization for continuous features
- A hidden layer with 50 neurons
- ReLU activation
- Dropout with a rate of 0.4
- Output layer for binary classification

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Loss Function | CrossEntropyLoss |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Epochs | 300 |
| Training Samples | 25,000 |
| Testing Samples | 5,000 |

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd census-income-classification
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
notebooks/census_income_workshop.ipynb
```

Run all cells to preprocess the data, train the model, and evaluate its performance.

## Evaluation

The notebook reports:

- Test loss
- Test accuracy
- Predictions for income classification

Actual evaluation results will be available after running the notebook with the dataset.

## Repository Structure

```text
census-income-classification/
│
├── notebooks/
│   └── census_income_workshop.ipynb
│
├── data/
│   └── income.csv
│
├── requirements.txt
└── README.md
```
