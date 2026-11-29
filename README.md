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

## Data

Lumos5G dataset (Narayanan et al., ACM IMC 2020): https://lumos5g.umn.edu/
The CSV file `Lumos5G-v1.0.csv` is included in this repository.