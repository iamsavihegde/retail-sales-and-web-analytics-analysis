**Project Overview**



This project combines retail sales prediction using machine learning with web analytics insights from the Google Analytics Demo E‑commerce dataset. The goal is to analyse product‑level and store‑level sales patterns, evaluate customer behaviour online, and produce business recommendations that support data‑driven decision‑making.



The work includes:



Data quality assessment



Exploratory data analysis (EDA)



Regression model development



Statistical significance testing



Web analytics interpretation



A full analytical report (3,000–4,000 words)



**Project Structure**



retail-sales-and-web-analytics-analysis/

│

├── data/

│   ├── training\_dataset.csv

│   ├── test\_dataset.csv

│   └── web\_analytics\_data.csv

│

├── notebooks/

│   ├── retail\_sales\_EDA.ipynb

│   ├── regression\_models.ipynb

│   └── web\_analytics\_analysis.ipynb

│

├── visuals/

│   ├── univariate\_plots/

│   ├── bivariate\_plots/

│   ├── multivariate\_plots/

│   ├── GA4\_charts/

│   └── correlation\_matrix.png

│

├── report/

│   ├── Retail\_Analysis\_Report.pdf

│   └── Executive\_Summary.docx

│

└── README.md



**Data Cleaning \& Preprocessing**



Missing Values

Visibility → replaced using category‑wise median



Weight → replaced using median



Size → replaced using mode  

(“Visibility had 526 missing values replaced using category-wise median” — from the report.)



Duplicate Removal

One duplicate row was identified and removed.



Categorical Corrections

Inconsistent labels such as LF → Low Fat and Reg → Regular were merged to maintain category integrity.



Outlier Handling

Price, Visibility, and Sales contained extreme right‑skewed outliers; these were analysed and treated appropriately.



Encoding \& Scaling

One‑hot encoding for categorical variables



StandardScaler applied to numerical features (trained only on training data to avoid leakage)



**Exploratory Data Analysis (EDA)**



Univariate Insights



Sales, Price, and Visibility are highly right‑skewed.



Low Fat products dominate the dataset.



Most stores are Medium sized.



Bivariate Insights



Sales vs Fat: Low Fat items sell more.



Sales vs Category: Clear variation across 16 product categories.



Sales vs Price: Weak positive relationship.



Sales vs Visibility: No meaningful correlation.



Multivariate Insights



Pairplots show weak relationships among numerical variables.



Correlation matrix confirms Price has the strongest (but still weak) correlation with Sales (0.17).



Store Type + Category combinations reveal Supermarket Type 3 as the strongest performer.



**Regression Models Developed**



**| No | Model               | MAE       | MSE       | RMSE  | R²   |**

**|----|---------------------|-----------|-----------|-------|------|**

**| 1  | Linear Regression   | 814.7922  | 1124457   | 1060  | 0.58 |**

**| 2  | Ridge Regression    | 814.7892  | 1124459   | 1060  | 0.58 |**

**| 3  | Lasso Regression    | 814.6024  | 1124205   | 1060  | 0.58 |**

**| 4  | Decision Tree       | 1034.946  | 2145619   | 1465  | 0.20 |**

**| 5  | Random Forest       | 763.419   | 1124745   | 1061  | 0.58 |**

**| 6  | Gradient Boosting   | 743.3383  | 1025696   | 1013  | 0.62 |**

**| 7  | XGBoost             | 796.2774  | 1222839   | 1106  | 0.55 |**

**| 8  | KNN Regressor       | 1011.568  | 1748886   | 1322  | 0.35 |**



**Statistical Significance Testing**



Paired t‑tests were performed to compare prediction errors:



GB vs RF → p = 0.281



GB vs Lasso → p = 0.763



RF vs Lasso → p = 0.580



All p‑values > 0.05 → no statistically significant difference.

However, Gradient Boosting was still chosen based on superior evaluation metrics.



**Web Analytics (GA4 Demo E‑commerce)**



**Key Insights**



Category Performance: “Lifestyle” performs well; “not set” indicates tagging issues.



Item Performance: Top items generate strong revenue; low performers need visibility boosts.



E‑commerce Funnel: Major drop‑offs at shipping and payment stages.



Device Performance: Desktop converts best; mobile has high sessions but lower purchases.



Landing Page Performance: Some pages have high views but low conversions → UX issues.



Sales Trend Over Time: Sales increase during promotions and fast-loading periods.



**Comparative Insights (Retail vs Web Analytics)**



| Insight Area                | Retail Dataset Findings (Parts 1 \& 2)                                      | Web Analytics Findings (GA4)                                                                 | Sales Strategy Recommendations                                                                                 |

|-----------------------------|-------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|

| Category Performance        | Household, Fruits \& Vegetables, and Dairy categories generate highest sales. | “Lifestyle” and top-selling branded items generate highest revenue; “not set” indicates tagging issues. | Promote high-performing categories, fix GA4 tagging, improve visibility for low-performing categories.        |

| Product Visibility          | Visibility has weak correlation; store size and layout strongly influence sales. | Landing pages with strong visibility convert better; low-visibility pages show high views but low purchases. | Improve product placement online/offline; redesign low-conversion landing pages with clearer product info.     |

| Customer Behaviour \& Dropoffs | Medium-sized stores perform best; poor layout reduces sales.                 | Checkout funnel shows drop-offs at shipping and payment stages; mobile users drop off more.     | Simplify checkout forms, improve mobile UX, provide clear shipping info and multiple payment options.          |

| Device / Store Type Performance | “Supermarket Type 3” stores perform best; Grocery Stores perform lowest.     | Desktop users convert more; mobile users generate more sessions but fewer purchases.            | Optimise mobile UX; apply successful store layout principles to website navigation and product discoverability. |

| Item-Level Performance      | High-value items generate strong revenue; low-value items vary in demand.     | Top items generate high revenue; lower items need visibility or promotional support.            | Run targeted promotions, improve visibility for low-revenue items, refine inventory planning using GA4 data.   |

| Sales Trends Over Time      | Sales vary



**Deliverables**



Full analytical report (PDF + DOCX)



Jupyter notebooks (EDA + ML + GA4 analysis)



Visualizations (PNG/JPEG)



Final sales predictions (Excel)



**Business Impact**



This project provides actionable insights for:



Improving product visibility



Optimising store layout and website UX



Enhancing category strategy



Reducing checkout drop-offs



Planning promotions based on customer behaviour



Selecting the best ML model for sales forecasting



**Tools \& Technologies**



Python (pandas, numpy, seaborn, matplotlib, sklearn)



Jupyter Notebook



Excel



Tableau



Google Analytics 4 (Demo E‑commerce Account)



**Author**



Savitri Hegde  

Master of Information Technology

Data Analysis • Machine Learning • Web Analytics

