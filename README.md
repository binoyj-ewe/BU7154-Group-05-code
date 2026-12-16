# BU7154 Group 05: what drives Airbnb review counts in New York and Bangkok?

Group assignment for **BU7154 Foundations of Business Analytics**, Trinity Business School, Trinity College Dublin (December 2026).
Group 05: Ishita Guha, Yanyu Chen, Yu Chen Huang, Ganavi Karthikeyan and Jewel Rose Binoy.

The project examines which host, listing and review characteristics are associated with the number of reviews an Airbnb listing receives (used as a proxy for completed bookings), and how these associations differ between New York and Bangkok.

## Contents

| File | What it is |
|---|---|
| `Airbnb_Combined_Code.ipynb` | All of the group's code in one notebook, in run order, with saved outputs |
| `1A_…` to `5_…` notebooks | The same code as one notebook per part (in this folder) |
| `requirements.txt` | Python packages used |

## Run order, inputs and samples

| Part | Notebook | Author | Input | Sample |
|---|---|---|---|---|
| 1A | `1A_data_cleaning_NewYork.ipynb` | Ishita Guha | Raw Inside Airbnb `listings.csv.gz`, `reviews.csv.gz` (New York) | 29,918 listings, 999,099 reviews |
| 1B | `1B_data_cleaning_Bangkok.ipynb` | Ishita Guha | Raw Inside Airbnb files (Bangkok); New York output of 1A | 30,922 listings, 721,646 reviews; writes `combined_cleaned_listings.csv.gz` (60,840 listings) |
| 2 | `2_EDA_statistical_testing.ipynb` | Jewel Rose Binoy | `combined_cleaned_listings.csv.gz` | All 60,840 listings; review-based tests on 42,754 reviewed listings |
| 3 | `3_loglinear_regression_hurdle_model.ipynb` | Yu Chen Huang | `combined_cleaned_listings.csv` | 60,840 listings, 80/20 split (48,672 train / 12,168 test); saves `model_train_test_split.csv` |
| 4 | `4_poisson_negative_binomial_regression.ipynb` | Yanyu Chen | `combined_cleaned_listings.csv`, `model_train_test_split.csv` | 60,840 listings, Part 3's split, per city |
| 5 | `5_cross_city_interactions_variable_importance.ipynb` | Ganavi Karthikeyan | `combined_cleaned_listings.csv` | 47,819 priced listings (Sample A); 33,743 reviewed listings (Sample B) |

Run Part 1A, then 1B. Parts 2–5 each start from the combined file and can be run independently, except that Part 4 needs the train/test split file saved by Part 3 (`model_train_test_split.csv`). Each notebook names its data path near the top (`PROJECT_DIR`, `DATA_PATH`, `file_path` or `DATA`); set it to where the files are on your machine.

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/) detailed listings and reviews. Snapshots: New York, 14–15 September 2026; Bangkok, 23–26 September 2026. Downloaded 29 October 2026 (New York) and 28 November 2026 (Bangkok).
- **Outcome:** `number_of_reviews`. The cleaning notebooks check that the number of review records per listing equals this value for every listing.
- **Sentiment:** each review is scored in its original language with `Horizon-Labs/multilingual-sentiment-small`. Scoring took about 28 hours on a CPU; the code saves checkpoints so an interrupted run can resume.
- **Seed:** group seed `BU7154G05`, converted to a numeric seed in Part 1 (no sampling was needed, as both cities have fewer than 50,000 listings).
- Data files are not stored in this repository because of their size.

## Methods

- **Part 1:** duplicate and ID checks, type conversion, amenity counts, outlier flags (kept, not deleted), multilingual sentiment, review features aggregated per listing and left-joined so zero-review listings are kept.
- **Part 2:** descriptive statistics, zero-review and overdispersion analysis, Mann–Whitney U, Kruskal–Wallis, Spearman, chi-square, Holm correction, VIF.
- **Part 3:** log-linear regression (OLS on log(1 + reviews), HC3 errors), city interaction tests, two-stage Hurdle model (logit + zero-truncated NB), out-of-sample comparison.
- **Part 4:** Poisson and Negative Binomial (NB2) count models per city with six predictors, dispersion tests and out-of-sample comparison on Part 3's test set. Standard errors are conventional; Part 5 reports host-clustered errors and adds host tenure, minimum nights and room type as controls.
- **Part 5:** pooled and city-effect NB2 models, City × predictor interactions, city-specific effects and marginal effects, variable importance, comparison with Biswas et al. (2020) and Sengupta et al. (2021).
