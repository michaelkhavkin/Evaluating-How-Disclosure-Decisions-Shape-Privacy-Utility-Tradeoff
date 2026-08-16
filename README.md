# Evaluating-How-Disclosure-Decisions-Shape-Privacy-Utility-Tradeoff
This repository contains the artifacts for the paper submission titled ``Evaluating How Disclosure Decisions Reshape the Privacy-Utility Trade-Off Under Local Differential Privacy’'.

# Repository Artifacts
-------
 
## Data
 
- `dataset.csv` is the anonymized survey export used as input to `analysis_code.ipynb`.
- The two `regression_dataset_*` files are an augmented, offer-level version of the responses. In the with-pricing condition each participant saw a sequence of monetary incentive offers and could accept at most one or decline all, so that file holds one row per offer; `accept_sharing` marks the single accepted offer, while every other offer, and every offer of a participant who declined all of them, is coded 0. The without-pricing condition had no offers, so that file holds one row per participant. Every row carries the disclosure decision (`accept_sharing`), the assigned privacy budget (`mapped_dp_eps`), the incentive offer, the perceived privacy-risk level, and the attitude and demographic responses.

## Code
 
- `analysis_code.ipynb` processes `dataset.csv`, derives the study variables, generates the two regression datasets, and runs the utility and privacy-risk analyses.
- `regression_models/logistic_regression_models.ipynb` fits the two nominal logistic regression models from the regression datasets and reports coefficients, odds ratios, and per-effect likelihood-ratio tests.

## Running the code
 
1. With `dataset.csv` in the working directory, run `analysis_code.ipynb` to regenerate the two files under `regression_models/` (The datasets used to fit the regression models are provided in the `regression_models` folder).
2. Run `regression_models/logistic_regression_models.ipynb` to fit and summarize the two models.


## Python packages
 
Python 3.8+ with: `pandas`, `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `patsy`, `pingouin`, `matplotlib`, `seaborn`, `geopy`.
 
```
pip install pandas numpy scipy scikit-learn statsmodels patsy pingouin matplotlib seaborn geopy
```
 
## Anonymization
 
Response identifiers carry no personal information. `ResponseId` is a system-generated identifier assigned to each response at random and independently of any personal information, so it is not personally identifiable. Released location data are the differentially private (perturbed) coordinates reported by participants.
