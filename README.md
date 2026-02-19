# Customer Shopping Behavior Analysis

## 📊 Project Overview
Data analysis of 3,900 customer transactions to identify revenue drivers, customer segmentation patterns, and opportunities to optimize marketing strategies and improve profitability.

**Business Question:** *How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

## 🎯 Key Findings

### Revenue Drivers
- **Male customers** contribute 67.7% of total revenue ($157,890)
- **Clothing category** dominates with 44.7% revenue share ($104,264)  
- **Loyal customers** (79.9% of base) drive sustainable revenue

### Problem Areas
- Only **27% subscription rate** despite equal spending patterns
- **Female customers under-represented** at 32.3% of revenue
- **Young adults (18-25)** significantly under-index at $34,630 revenue

### Strategic Recommendations
1. **Subscription Growth Program** - Target 40% subscription rate (+$30K revenue)
2. **Female Customer Acquisition** - Expand product line and targeted marketing
3. **Loyalty Rewards Program** - Tiered benefits to increase purchase frequency

## 🔧 Tools & Technologies
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **SQL** (MySQL)
- **Power BI** (Interactive Dashboard)
- **Jupyter Notebook** (Analysis & Documentation)

## 📁 Repository Structure
```
customer-shopping-analysis/
├── README.md                          # Project overview
├── data/
│   ├── raw/
│   │   └── customer_shopping_behavior.csv
│   └── cleaned/
│       └── customer_shopping_behavior_CLEANED.csv
├── notebooks/
│   └── customer_analysis.ipynb        # Python analysis
├── sql/
│   └── customer_queries.sql           # 10 business queries
├── dashboard/
│   ├── customer_dash.pbix             # Power BI file
│   └── screenshots/
│       └── dashboard_overview.png
├── reports/
│   ├── Executive_Summary.pdf          # 1-page summary
│   └── Full_Analysis_Report.docx      # Comprehensive report
└── requirements.txt                   # Python dependencies
```

## 📈 Key Metrics
- **Total Customers:** 3,900
- **Total Revenue:** $233,081
- **Average Purchase:** $59.76
- **Customer Satisfaction:** 3.75/5.0
- **Loyalty Rate:** 79.9% (>10 purchases)
- **Subscription Rate:** 27.0%

## 🚀 Quick Start

### Prerequisites
```bash
Python 3.8+
MySQL 8.0+
Power BI Desktop
```

### Installation
```bash
# Clone repository
git clone https://github.com/yourusername/customer-shopping-analysis.git
cd customer-shopping-analysis

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebook
jupyter notebook notebooks/customer_analysis.ipynb
```

### Database Setup
```bash
# Import data to MySQL
mysql -u root -p < sql/database_setup.sql

# Run analysis queries
mysql -u root -p customer_behavior < sql/customer_queries.sql
```

## 📊 Analysis Workflow

### 1. Data Cleaning (Python)
- Handle 37 missing values in Review Rating (0.95%)
- Impute using category-wise median
- Standardize column names to snake_case
- Create age_group and purchase_frequency features

### 2. Exploratory Data Analysis
- Revenue trends across demographics
- Product performance analysis
- Customer segmentation (New/Returning/Loyal)
- Discount effectiveness analysis

### 3. SQL Business Intelligence
10 critical business questions answered:
1. Revenue by gender
2. High-spending discount users
3. Top-rated products
4. Shipping type comparison
5. Subscriber analysis
6. Discount-dependent products
7. Customer segmentation
8. Top products per category
9. Repeat buyer patterns
10. Revenue by age group

### 4. Power BI Dashboard
Interactive visualizations with:
- KPI cards (Revenue, AOV, Rating)
- Revenue by category/age group
- Customer demographics
- Subscription analysis
- Dynamic filters

## 💡 Business Impact

### Projected Outcomes (12-18 months)
| Initiative | Revenue Impact |
|-----------|----------------|
| Subscription Growth (+13%) | +$30,000 |
| Female Customer Expansion | +$35,000 |
| Young Adult Acquisition | +$35,000 |
| Loyalty Program | +$20,000 |
| **TOTAL INCREASE** | **+$120,000 (51%)** |

## 📝 Documentation
- **Executive Summary:** reports/Executive_Summary.pdf
- **Full Analysis:** reports/Full_Analysis_Report.docx
- **Python Notebook:** notebooks/customer_analysis.ipynb
- **SQL Queries:** sql/customer_queries.sql

## 🎓 Skills Demonstrated
- Data cleaning and preparation
- Exploratory data analysis
- Statistical analysis
- SQL query optimization
- Data visualization
- Business intelligence
- Strategic recommendations
- Stakeholder communication

## 📞 Contact
For questions or additional analysis:
- **Email:** adarshyadav99772@gmail.com
- **LinkedIn:** www.linkedin.com/in/adarsh-yadav-bb2163246
- **Portfolio:** 

## 📄 License
This project is created for educational and portfolio purposes.

---
*Analysis completed as part of Data Analyst Internship Challenge - February 2026*
