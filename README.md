This project explores the Wisconsin Diagnostic Breast Cancer dataset to compare malignant and benign tumor cell features and test a baseline classification model. After loading wdbc.data and confirming there are no missing values across the 30 numeric features, exploratory charts show that malignant cases tend to have larger mean radius values and strong positive correlations among size-related features like radius, perimeter, and area. Finally, a standardized logistic regression model trained on an 80/20 split achieves strong test accuracy, demonstrating how clean preprocessing, visual exploration, and a simple algorithm can uncover clear patterns in tabular data.
## Exploratory Data Analysis Chart

![WDBC EDA Overview](wdbc_eda_overview.png)

## Pseudocode
START
1. Load wdbc.data (and inspect wdbc.names for feature descriptions).
2. Assign column names: [id, diagnosis, 30 numerical features].
3. Clean data: check missing values, data types, and class counts (M vs. B).
4. Perform EDA:
- Compute summary statistics grouped by diagnosis.
- Generate visualizations (class balance, feature distributions, correlations).
5. Run baseline algorithm:
- Encode diagnosis (M -> 1, B -> 0) and split into train/test sets.
- Standardize features and fit LogisticRegression.
- Evaluate accuracy and confusion matrix.
6. Publish notebook and summary to GitHub and GitHub Pages.

END
