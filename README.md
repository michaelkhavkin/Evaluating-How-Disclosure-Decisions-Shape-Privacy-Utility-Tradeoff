# Evaluating How Disclosure Decisions Reshape the Privacy-Utility Trade-Off Under Local Differential Privacy

This repository contains the artifacts for the paper "Evaluating How Disclosure Decisions Reshape the Privacy-Utility Trade-Off Under Local Differential Privacy".

## Survey protocol

- `survey_protocol.pdf` documents the questionnaire shown to participants.

## Data

- `dataset.csv` is the anonymized survey export (817 participants, one row each) used as input to `analysis_code.ipynb`. It holds the assigned condition, the attitude and demographic responses, the assigned privacy risk and privacy budget (`max_random_privacy_risk_dp`, `mapped_dp_eps`), the incentive offers and BDM outcomes, and the disclosure decisions: `accept_sharing` (agreed to share) and `disclosed_location` (`True` if the participant actually shared a location). It contains no location data: all reported, platform-estimated, and perturbed locations (coordinates, cities, states, regions, and distances) were removed before release.
- The two `regression_dataset_*` files are an augmented, offer-level version of the responses. In the with-pricing condition each participant saw a sequence of monetary incentive offers and could accept at most one or decline all, so that file holds one row per offer; `accept_sharing` marks the single accepted offer, while every other offer, and every offer of a participant who declined all of them, is coded 0. The without-pricing condition had no offers, so that file holds one row per participant. Every row carries the disclosure decision (`accept_sharing`), the assigned privacy budget (`mapped_dp_eps`), the incentive offer, the perceived privacy-risk level, and the attitude and demographic responses.
- `census_B20004_income_state_gender_education.csv` holds median earnings by state, sex, and educational attainment, used by `analysis_code.ipynb` in the salary prediction analysis. Source: U.S. Census Bureau, American Community Survey 1-Year Estimates (2023), table B20004, "Median Earnings in the Past 12 Months by Sex by Educational Attainment for the Population 25 Years and Over" (https://data.census.gov/table/ACSDT1Y2023.B20004).

## Demo

- `demo/index.html` is an interactive web page demonstrating the location privatization mechanism used in the DP conditions (k-ary randomized response over a 41 × 21 grid of the United States). Open it in a browser, or online at https://michaelkhavkin.github.io/Evaluating-How-Disclosure-Decisions-Shape-Privacy-Utility-Tradeoff/demo/index.html

## Code

- `analysis_code.ipynb` processes `dataset.csv`, derives the study variables, generates the two regression datasets, and runs the utility and privacy-risk analyses.
- `regression_models/logistic_regression_models.ipynb` fits the two nominal logistic regression models from the regression datasets and reports coefficients, odds ratios, and per-effect likelihood-ratio tests.

## Python packages

Python 3.10 with the package versions listed in `requirements.txt`: `pandas`, `numpy`, `scipy`, `scikit-learn`, `statsmodels`, `patsy`, `pingouin`, `matplotlib`, `seaborn`, `geopy`. You also need Jupyter to open the notebooks.

```
pip install -r requirements.txt
pip install notebook
```

## Anonymization

Response identifiers carry no personal information. `ResponseId` is a system-generated identifier assigned to each response at random and independently of any personal information, so it is not personally identifiable. The released dataset contains no location data, perturbed or otherwise; only the binary indicator `disclosed_location` records whether a participant shared a location.

## Citation

If you use these artifacts, please cite our paper:

```bibtex
@inproceedings{khavkin2027disclosure,
  author    = {Khavkin, Michael and Toch, Eran},
  title     = {Evaluating How Disclosure Decisions Reshape the Privacy-Utility
               Trade-Off Under Local Differential Privacy},
  booktitle = {36th USENIX Security Symposium (USENIX Security 27)},
  year      = {2027},
  publisher = {USENIX Association}
}
```

## License

The code, data, and survey protocol in this repository are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0).
