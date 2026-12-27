# Marketing-E-Commerce-Behavior-Analysis-
# Marketing & E-commerce Analytics – Exploratory Data Analysis

📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on marketing and e-commerce data to identify sales trends, customer purchasing behaviour, campaign effectiveness, product performance, and business growth opportunities.

The analysis uses five interconnected datasets covering the period from **January 2021 to December 2023**. Python libraries are used to clean, process, analyse, and visualise the data to generate meaningful business insights and data-driven recommendations.

🎯 Project Objectives

- Understand customer demographics and purchasing behaviour.
- Identify top-performing products, categories, and markets.
- Analyse marketing campaign effectiveness and conversion rates.
- Evaluate website performance through A/B testing.
- Investigate sales trends and seasonal patterns.
- Understand customer retention and repeat purchasing behaviour.
- Analyse the impact of discounts on sales.
- Identify business challenges and recommend improvements.

📂 Dataset Description

The project uses five interconnected datasets:

| Dataset | Description |
|---|---|
| `customers.csv` | Customer information and demographics |
| `products.csv` | Product details, categories, and pricing |
| `campaigns.csv` | Marketing campaign information |
| `transactions.csv` | Order and transaction records |
| `events.csv` | Customer website activity and interaction events |

**Data Period:** January 2021 – December 2023

🛠️ Technologies & Libraries Used

- **Python** – Data analysis and processing
- **Jupyter Notebook** – Interactive analysis
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **SciPy** – Statistical testing

🔍 Project Workflow

The analysis follows these major steps:

1. **Data Importation:** Loading five datasets using Pandas.
2. **Initial Data Analysis:** Exploring dataset structure, dimensions, data types, and descriptive statistics.
3. **Data Cleaning:** Handling missing values, duplicate records, inconsistent categories, and date-related issues.
4. **Univariate Analysis:** Analysing individual numerical and categorical variables.
5. **Bivariate Analysis:** Exploring relationships between pairs of variables.
6. **Multivariate Analysis:** Investigating relationships among multiple variables.
7. **Time-Series Analysis:** Identifying revenue trends, seasonal patterns, and purchasing behaviour over time.
8. **Sequential Analysis:** Examining customer journeys and website conversion funnels.
9. **Statistical Analysis:** Applying hypothesis testing, correlation analysis, and A/B testing.
10. **Business Insights:** Answering key business questions and developing actionable recommendations.

📊 Key Findings & Business Insights

Some of the major findings from the analysis include:

- **Revenue Distribution:** Electronics and Home categories contribute approximately 65% of total net revenue.
- **Premium Products:** Premium products generate approximately 77% of total revenue.
- **A/B Testing:** Website Variant B achieves a 6.30% purchase rate compared to 4.74% for the Control group.
- **Marketing Campaigns:** Campaign traffic achieves approximately four times the conversion rate of untagged traffic.
- **Discount Effectiveness:** Discounts do not significantly increase units purchased, while average order value decreases with higher discounts.
- **Customer Retention:** Approximately 62% of buyers make only one purchase.
- **Seasonality:** November and December account for approximately 21% of total revenue.
- **Conversion Funnel:** View-to-click and cart-to-purchase stages are major areas of customer drop-off.

💡 Business Recommendations

Based on the findings, the project proposes the following improvements:

- Prioritise the better-performing website variant after further validation.
- Allocate marketing resources towards high-converting traffic sources.
- Improve cart recovery and checkout experiences.
- Reduce unnecessary blanket discounting.
- Focus on premium products and high-performing categories.
- Introduce customer retention and re-engagement strategies.
- Plan marketing campaigns around seasonal shopping patterns.
- Improve data collection and tracking for more reliable business analysis.

⚠️ Limitations

- Approximately 10.1% of transactions have missing product and revenue information.
- Some transaction and event dates precede customer signup or product launch dates.
- Shared session identifiers limit accurate user-level funnel analysis.
- A/B testing results require further validation using user-level randomisation.
- Missing campaign expenditure and profit-margin data prevent accurate ROI and ROAS calculations.
- The analysis covers only three years of historical data.

🚀 How to Run the Project

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd marketing-ecommerce-eda
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the notebook**

Open `EDA_Marketing_Ecommerce_Final.ipynb` and execute the cells sequentially.

**Note:** Keep the five CSV datasets inside the `data/` directory, as referenced in the notebook.

📁 Project Structure

```text
Marketing-Ecommerce-EDA/
│
├── data/
│   ├── customers.csv
│   ├── products.csv
│   ├── campaigns.csv
│   ├── transactions.csv
│   └── events.csv
│
├── charts/
│   ├── all_bivariate/
│   ├── insights.json
│   └── key.json
│
├── EDA_Marketing_Ecommerce_Final.ipynb
│
└── README.md
```

📌 Conclusion

This project demonstrates how exploratory data analysis and statistical techniques can transform raw marketing and e-commerce data into meaningful business insights.

The findings highlight the importance of website conversion optimisation, customer retention, effective campaign management, product strategy, and reliable data collection in improving overall business performance.

---

**Project Domain:** Data Analytics | Marketing Analytics | E-commerce Analytics

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook
