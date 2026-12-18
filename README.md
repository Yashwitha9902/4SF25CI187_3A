# Google Play Store Apps — Exploratory Data Analysis & Feature Engineering

**Name:** YASHWITHA

**USN:** 4SF25CI187 

**Section:** 3A

## Project Overview
In this project, I analyzed the Google Play Store Apps dataset to understand what drives app downloads, user ratings, and pricing patterns across different categories. I cleaned messy real-world records, visualized key trends, and created 11 new features to make the dataset ready for future predictive modeling.

## Dataset Details
- **Source:** Google Play Store Apps Dataset (`googleplaystore.csv`)
- **Domain:** Mobile App Ecosystem / Digital Marketplace
- **Original Dimensions:** 10,841 rows × 13 columns
- **Final Cleaned Dimensions:** 9,659 rows × 25 columns (after removing duplicates/corrupted rows and adding engineered features)
- **Key Attributes:** `App`, `Category`, `Rating`, `Reviews`, `Size`, `Installs`, `Type`, `Price`, `Content Rating`, `Genres`, `Last Updated`, `Current Ver`, `Android Ver`

## Methodology & Data Cleaning
1. **Removed Invalid Record:** Found a corrupted row (`Life Made WI-Fi Touchscreen Photo Frame`) where a missing category shifted all values left and produced an impossible rating of `19.0`. Dropped this row.
2. **Handled Duplicate Apps:** Many apps appeared multiple times due to repeated scraping with slightly updated review counts. Sorted by `Reviews` descending and kept the latest entry per app (`1,181` duplicates removed).
3. **Fixed Data Types:** Converted `Reviews`, `Installs` (removed `+` and `,`), `Price` (removed `$`), and `Size` (converted `M` and `k` into numeric megabytes in `Size_MB`) into numeric formats. Converted `Last Updated` into `datetime`.
4. **Imputed Missing Values:** Filled missing `Rating` and `Size_MB` values using category-wise medians, and filled remaining small categorical nulls with mode/`Unknown`.

## Key Findings from EDA
1. **Top Categories:** `FAMILY` (1,832 apps), `GAME` (959 apps), and `TOOLS` (827 apps) have the highest number of apps on the store.
2. **Rating Distribution:** Ratings are left-skewed, with most apps clustering between **4.1 and 4.6** (overall median is `4.3`).
3. **Free vs. Paid Split:** Over **92%** of apps are Free, while Paid apps make up less than 8% of the catalog.
4. **Paid App Quality:** Paid apps hold a slightly higher median rating (`4.4`) than Free apps (`4.3`), though with much smaller download volumes.
5. **Reviews & Installs Correlation:** `Reviews` and `Installs` show a strong positive correlation (`0.63`), confirming that user feedback scales with download reach.
6. **File Size by Category:** `GAME` apps have significantly larger median file sizes and heavier upper outliers compared to `TOOLS` or `BUSINESS` apps.
7. **Extreme Price Outliers:** While most paid apps are priced under `$10`, novelty apps (such as *"I am Rich"* variants) priced at **$399.99–$400.00** create sharp upward outliers.
8. **Audience Rating:** Around **82%** of apps are rated `Everyone`, while `Mature 17+` apps appear primarily in `DATING` and `SOCIAL`.
9. **Rating Volatility in Low-Review Apps:** Apps with fewer than 100 reviews often show extreme `5.0` or `1.0` scores, whereas apps with over 10,000 reviews stabilize between `4.0` and `4.7`.
10. **Price vs. Rating:** `Price` has virtually no correlation (`-0.02`) with `Rating`, showing that higher prices do not guarantee better user ratings.

## Engineered Features
1. **`Update_Year` & `Update_Month`:** Extracted from `Last Updated` to track update timing.
2. **`Days_Since_Update`:** Number of days between an app's last update and the dataset's latest date (`August 8, 2018`), measuring maintenance freshness.
3. **`Review_Install_Ratio`:** `Reviews / (Installs + 1)` to measure how actively users leave reviews relative to total installs.
4. **`Estimated_Revenue`:** `Price * Installs` to estimate baseline gross download revenue for paid apps.
5. **`Log_Installs`:** Log transformation (`log1p`) of `Installs` to reduce right-skewness.
6. **`Size_Category`:** Bins `Size_MB` into `Small (<10MB)`, `Medium (10-50MB)`, and `Large (>50MB)`.
7. **`Rating_Tier`:** Segments `Rating` into `Poor (<3.5)`, `Average (3.5-4.2)`, and `Top Rated (>4.2)`.
8. **`Primary_Genre`:** Extracts the main genre from compound genre labels (e.g., `Art & Design;Creativity` -> `Art & Design`).
9. **`Is_Multi_Genre`:** Binary indicator (`1` or `0`) showing whether an app carries multiple sub-genres.
10. **`Popularity_Score`:** `Rating * log1p(Reviews)` to rank overall app popularity by weighting star ratings with review volume.

## Repository Files
- `EDA_Feature_Engineering.ipynb`: Complete Jupyter Notebook containing data loading, cleaning, EDA visualizations, observations, and feature engineering.
- `googleplaystore.csv`: Original raw dataset.
- `googleplaystore_cleaned.csv`: Processed dataset with cleaned columns and engineered features.
- `README.md`: Project summary, findings, and setup instructions.


