# Evaluating How Disclosure Decisions Reshape the Privacy-Utility Trade-Off Under Local Differential Privacy

This repository contains the artifacts for the paper "Evaluating How Disclosure Decisions Reshape the Privacy-Utility Trade-Off Under Local Differential Privacy".

## Survey protocol

- `survey_protocol.pdf` documents the questionnaire shown to participants: the condition-specific scenario descriptions, the Becker–DeGroot–Marschak (BDM) incentive procedure, the comprehension checks, the data disclosure offers, the location disclosure form, and the attitude and demographic questions.

## Data

- `dataset.csv` is the anonymized survey export used as input to `analysis_code.ipynb`.
- The two `regression_dataset_*` files are an augmented, offer-level version of the responses. In the with-pricing condition each participant saw a sequence of monetary incentive offers and could accept at most one or decline all, so that file holds one row per offer; `accept_sharing` marks the single accepted offer, while every other offer, and every offer of a participant who declined all of them, is coded 0. The without-pricing condition had no offers, so that file holds one row per participant. Every row carries the disclosure decision (`accept_sharing`), the assigned privacy budget (`mapped_dp_eps`), the incentive offer, the perceived privacy-risk level, and the attitude and demographic responses.
- `census_B20004_income_state_gender_education.csv` holds median earnings by state, sex, and educational attainment, used by `analysis_code.ipynb` in the salary prediction analysis. Source: U.S. Census Bureau, American Community Survey 1-Year Estimates (2023), table B20004, "Median Earnings in the Past 12 Months by Sex by Educational Attainment for the Population 25 Years and Over" (https://data.census.gov/table/ACSDT1Y2023.B20004).

## Code

- `analysis_code.ipynb` processes `dataset.csv`, derives the study variables, generates the two regression datasets, and runs the utility and privacy-risk analyses.
- `regression_models/logistic_regression_models.ipynb` fits the two nominal logistic regression models from the regression datasets and reports coefficients, odds ratios, and per-effect likelihood-ratio tests.

## Running the code

1. With `dataset.csv` in the working directory, run `analysis_code.ipynb` to regenerate the two `regression_dataset_*` files. Copies of both files are already provided in the `regression_models/` folder.
2. Run `regression_models/logistic_regression_models.ipynb` to fit and summarize the two models.

## Python packages

Python 3.10 with the package versions listed in `requirements.txt`: `pandas`, `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `patsy`, `pingouin`, `matplotlib`, `seaborn`, `geopy`. You also need Jupyter to open the notebooks.

```
pip install -r requirements.txt
pip install notebook
```

## Anonymization

Response identifiers carry no personal information. `ResponseId` is a system-generated identifier assigned to each response at random and independently of any personal information, so it is not personally identifiable. Released location data are the differentially private (perturbed) coordinates reported by participants.

## License

The code, data, and survey protocol in this repository are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0); see `LICENSE`. You may share and adapt them for any purpose, provided you give appropriate credit. If you use these materials, please cite the paper above. The census file is U.S. Census Bureau data in the public domain and is not covered by this license.
