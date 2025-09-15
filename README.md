# IMDB-Ratings-Analysis-Modeling
This project analyzes IMDb show ratings to understand rating trends, handle outliers, and build predictive regression models. We performed data cleaning, exploratory visualization, and compared several regression approaches to model the relationship between vote count and average rating.

Data Cleaning & Preprocessing

Removed duplicates to ensure only unique entries.
Dropped rows with missing values to improve data integrity.
Identified and removed extreme outliers using boxplots to reduce their skew in modeling.
Data Visualization

Used boxplots: observed overall rating distribution & extreme outliers.
Histograms revealed that most shows have ratings between 6 and 8.
Bar plots of top-rated shows helped highlight which shows/users are at rating highs.
Modeling & Evaluation

Built Simple Linear Regression (SLR), Multiple Linear Regression (MLR), and Polynomial Regression models to predict vote_average from vote_count (and possibly other features).
Evaluated models using R² (coefficient of determination) and Mean Squared Error (MSE).
Found that MLR tends to perform better than SLR, capturing more complexity in relationships.
Outlier Discussion

After removing extreme outliers, smaller outliers remain — expected in real datasets.
These represent natural variability (e.g., unique ratings, uncommon shows) rather than errors.
They do not significantly affect the overall model when significant outliers are handled.

