# Summary Report — Customer Purchase Behavior Analyzer

## Theory

**Data Cleaning.** Missing numerical values were handled with `SimpleImputer(strategy='mean')`,
and missing categorical values with most-frequent imputation, since these are the standard,
distribution-preserving defaults for each data type. `KNNImputer` was demonstrated as a
multivariate-aware alternative that estimates a missing value from the values of its nearest
neighbors rather than a single global statistic.

**Outlier Handling.** Two detection methods were compared on `sales.amount`: the **Z-score**
method (flags points >3 standard deviations from the mean) and the **IQR** method (flags points
outside 1.5×IQR from the quartiles). Z-score assumes an approximately normal distribution; IQR
does not. Because transaction amounts are right-skewed, IQR is the more robust, dataset-appropriate
choice and was used for outlier removal. **Winsorization** (capping values at the 5th/95th
percentile rather than deleting rows) was applied to `products.price` instead, since the product
catalog only has 50 rows and removing any would meaningfully shrink the dataset.

**Transformation & Scaling.** Categorical variables were encoded with the technique matching
their structure: Label Encoding for a binary flag (`is_metro`), One-Hot Encoding for nominal
fields (`gender`, `payment_type`), and Ordinal Encoding for the ordered `spending_group`
(Low < Medium < High) created via quantile binning. Log1p and square-root transforms reduced the
right-skew of `amount`. `StandardScaler` (mean 0, std 1) and `MinMaxScaler` (range 0–1) were both
applied and compared — StandardScaler suits algorithms assuming normally distributed inputs
(e.g., linear/logistic regression), while MinMaxScaler suits distance- or bounded-input methods
(e.g., neural nets, KNN).

## Observations

| Metric | Before | After |
|---|---|---|
| Users records | 200 | 200 |
| Sales records | 1000 | 947 (53 IQR outliers removed) |
| Products records | 50 | 50 |
| Missing values (total, all tables) | 0 | 0 |
| Outliers in `sales.amount` (IQR) | 53 | 13 |
| Customer-level engineered features | — | 14 |

The raw data was already free of nulls and duplicate rows, so the imputers ran in a
data-quality-check capacity — the pipeline is written to actively fix these issues if a future
data refresh introduces them. The dominant real-world problem in this dataset was **outliers in
transaction amount**, which the IQR method addressed. Fourteen new customer-level features
(total/average spend, purchase frequency, recency, spending segment, and per-category spend) were
constructed and merged with the cleaned user profiles to produce `final_cleaned_dataset.csv`
(200 rows × 27 columns), ready for downstream analytics or ML.
