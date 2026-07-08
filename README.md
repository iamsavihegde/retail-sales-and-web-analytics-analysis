**Project Overview**



Retail Sales & Web Analytics Analysis
A combined machine learning + web analytics project delivering actionable business insights.



Table of Contents
Data Cleaning & Preparation

Exploratory Data Analysis

Regression Models

Statistical Significance Testing

Web Analytics Insights

Comparative Analysis

Deliverables

Business Impact

Tools & Technologies

Author

<h2 id="data-cleaning-preparation">🧹 Data Cleaning & Preparation</h2>

Missing Values

Visibility → category‑wise median

Weight → median

Size → mode

Duplicate Removal

One duplicate row removed

Categorical Corrections

LF → Low Fat

Reg → Regular

Outlier Handling

Price, Visibility, Sales had extreme right‑skewed outliers

Encoding & Scaling

One‑hot encoding

StandardScaler applied to numerical features

<h2 id="exploratory-data-analysis-eda">🔍 Exploratory Data Analysis (EDA)</h2>

Univariate Insights
Sales, Price, Visibility → right‑skewed

Low Fat products dominate

Most stores are Medium sized

Bivariate Insights
Low Fat items sell more

Category strongly influences sales

Price has weak positive relationship

Visibility has no meaningful correlation

Multivariate Insights
Weak relationships among numerical variables

Price has strongest correlation with Sales (0.17)

Supermarket Type 3 stores perform best

<h2 id="regression-models">🤖 Regression Models</h2>

| No | Model               | MAE       | MSE       | RMSE  | R²   |
|----|---------------------|-----------|-----------|-------|------|
| 1  | Linear Regression   | 814.7922  | 1124457   | 1060  | 0.58 |
| 2  | Ridge Regression    | 814.7892  | 1124459   | 1060  | 0.58 |
| 3  | Lasso Regression    | 814.6024  | 1124205   | 1060  | 0.58 |
| 4  | Decision Tree       | 1034.946  | 2145619   | 1465  | 0.20 |
| 5  | Random Forest       | 763.419   | 1124745   | 1061  | 0.58 |
| 6  | Gradient Boosting   | 743.3383  | 1025696   | 1013  | 0.62 |
| 7  | XGBoost             | 796.2774  | 1222839   | 1106  | 0.55 |
| 8  | KNN Regressor       | 1011.568  | 1748886   | 1322  | 0.35 |

Best Model: Gradient Boosting Regressor

<h2 id="statistical-significance-testing">📊 Statistical Significance Testing</h2>

Paired t‑tests:

GB vs RF → p = 0.281

GB vs Lasso → p = 0.763

RF vs Lasso → p = 0.580

All p‑values > 0.05 → no significant difference.
Gradient Boosting chosen based on metrics.

<h2 id="web-analytics-insights">🌐 Web Analytics Insights (GA4)</h2>

Lifestyle category performs best

“Not set” category → tagging issue

Checkout drop‑offs at shipping & payment

Desktop converts best; mobile has lower purchases

Some landing pages have high views but low conversions

Sales increase during promotions

<h2 id="comparative-analysis">🔗 Comparative Insights (Retail vs Web Analytics)</h2>

| Insight Area                | Retail Findings                                      | Web Analytics Findings                                                                 | Recommendations                                                                                 |
|-----------------------------|-------------------------------------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Category Performance        | Household, Fruits & Vegetables, Dairy highest sales   | Lifestyle highest; “not set” indicates tagging issues                                    | Promote high performers; fix tagging; improve visibility                                       |
| Product Visibility          | Weak correlation; layout influences sales             | High-visibility landing pages convert better                                             | Improve placement; redesign low-conversion pages                                               |
| Customer Behaviour          | Medium stores perform best                            | Drop-offs at shipping & payment; mobile users drop more                                  | Simplify checkout; improve mobile UX                                                           |
| Device / Store Type         | Supermarket Type 3 best; Grocery lowest               | Desktop converts best; mobile has more sessions but fewer purchases                      | Optimise mobile UX; improve navigation                                                         |
| Item-Level Performance      | High-value items strong; low-value vary               | Top items strong; low performers need visibility                                         | Targeted promotions; refine inventory planning                                                 |
| Sales Trends Over Time      | Varies by category & store type                       | Sales increase during promotions & fast-loading periods                                  | Align promotions; ensure fast page loading                                                     |
<h2 id="deliverables">📎 Deliverables</h2>

Full analytical report (PDF + DOCX)

Jupyter notebooks

Visualizations

Final sales predictions

<h2 id="business-impact">🎯 Business Impact</h2>

Improved product visibility

Better store layout & UX

Enhanced category strategy

Reduced checkout drop-offs

Stronger promotional planning

Accurate sales forecasting

<h2 id="tools--technologies">🛠️ Tools & Technologies</h2>

Python (pandas, numpy, seaborn, sklearn)

Jupyter Notebook

Excel

Tableau

Google Analytics 4

<h2 id="author">👤 Author</h2>

Savitri Hegde  
Master of Information Technology
Data Analysis • Machine Learning • Web Analytics


