# Predicting house prices in Jaipur

**Syed Asrar C** · Vertexworth Machine Learning internship · [Week 1](https://vertexworth.in/courses/machine-learning/#week-1)

A Jaipur property dealer wants an initial estimate for a home. This project compares two regression models and shows what similar homes were advertised for. The model estimates asking prices in the dataset. Current sale prices require fresh transaction data.

## Run the notebook

1. Download [Jaipur_House_Prices.ipynb](Jaipur_House_Prices.ipynb).
2. In [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook** and select the downloaded file.
3. Choose **Runtime → Run all**. The notebook contains the Jaipur data and saved outputs. No separate CSV, account key or GPU is needed.
4. In section 6, change the home details and rerun that cell to compare the two predictions with nearby examples from the same locality.

For local use, open the notebook in Jupyter with Python 3, pandas, NumPy, matplotlib and scikit-learn 1.2 or later. The saved results use scikit-learn 1.8.0 and seed 42.

## Findings

| Method | Mean absolute error on 175 test listings |
| --- | ---: |
| Training median | ₹18,24,743 |
| Linear regression | ₹14,10,623 |
| Random forest | ₹11,68,214 |

The forest reduced the average miss by 17.2% relative to linear regression on this split. Shuffling each input independently showed that floor area, locality and bedroom count mattered most to the linear model. The three charts examine the price distribution, the relationship with floor area and the median rate per square foot across six localities.

For a 1,200 sq ft, ready-to-move 2 BHK resale home in Jagatpura with the RERA flag set to zero, the linear estimate is ₹32.71 lakh and the forest estimate is ₹30.51 lakh. The middle half of the 38 similar training listings falls between ₹26.00 lakh and ₹38.93 lakh. This range describes the comparison group.

## Data and evaluation

The [House Price Prediction Challenge](https://www.kaggle.com/datasets/anmolkumar/house-price-prediction-challenge) training data was obtained from [srikanth2102's public CSV](https://github.com/srikanth2102/Predict-the-house-prices-in-India/blob/main/train.csv). The notebook includes seven fields for the 962 Jaipur listings out of 29,451 records.

The analysis covers 1–4 BHK homes of 400–3,000 sq ft. It excludes 33 out-of-scope records, 18 duplicates after rounding and one exceptional ₹42 crore listing pending verification. That leaves 735 training and 175 test homes. Matching locality, bedroom count and rounded area stay together in one split. The notebook also reports how the unusually expensive listing changes the evaluation.

The price per square foot is used for screening and exploration only. It would reveal the target if used as a model input. Listing dates, building condition and verified sale prices are missing, so the estimates are for learning purposes.
