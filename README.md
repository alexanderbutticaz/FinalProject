# Predicting 5G Throughput Bands with Machine Learning

Predicts whether the next second of 5G throughput will be low, medium, or high
using the Lumos5G dataset. Compares a persistence baseline ("same band as now"),
a decision tree, and a random forest classifier.

Adapted from Multivariate_Classical.ipynb in
https://github.com/av-troshin77/5gthroughput (regression changed to classification).

## Results (24 held-out test runs)

| Method | Macro-F1 |
| --- | --- |
| Baseline | 0.787 |
| Decision tree | 0.800 |
| Random forest | 0.811 |

## How to run

1. Install Python 3.11 or newer.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `project.ipynb` and click Run All.

## Feature-group ablation

The random forest retrained on subsets of the inputs:

| Inputs used | Macro-F1 |
| --- | --- |
| Current throughput only (1 input) | 0.802 |
| Throughput history (last 5 s) | 0.803 |
| Signal only (no throughput) | 0.603 |
| Throughput + signal | 0.810 |
| All features (main model) | 0.811 |

The current speed alone already beats the baseline, because the model learns
better band cutoffs than the fixed ones. 5G signal measurements add a small,
consistent gain; past seconds, movement and location add almost nothing.

## Data

Lumos5G dataset (Narayanan et al., ACM IMC 2020): https://lumos5g.umn.edu/
The CSV file `Lumos5G-v1.0.csv` is included in this repository.