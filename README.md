# Shoe Sales — Hypothesis Testing & Insights

A professional, reproducible analysis of a retail **shoe sales** dataset using Python.  
This project investigates how different factors such as country, gender, product type, discount, and pricing influence overall sales performance.  
The analysis leverages descriptive statistics and hypothesis testing to uncover meaningful business insights.

---

## 📊 Project Overview
- **Goal:** Identify significant differences that impact revenue and profitability.  
- **Methods:** Hypothesis testing, correlation analysis, ANOVA, and data visualization.  
- **Output:** Actionable recommendations for pricing, discounting, and inventory strategy.

---

## 🧠 Dataset
- **File:** `data/shoes.csv`  
- **Key Columns:** `Country`, `Gender`, `ProductID`, `UnitPrice`, `Discount`, `__Revenue__`  
- **Size:** Medium-scale structured dataset (multiple shops and regions).  

---

## ⚙️ Getting Started

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook


📁 Repository Structure
shoe_sales_project/
├── data/
│   └── shoes.csv
├── notebooks/
│   └── Shoe_Sales_Hypothesis_Testing.ipynb
├── images/
│   ├── sales_by_region.png
│   ├── discount_effect.png
│   ├── gender_category_sales.png
│   └── revenue_distribution.png
├── README.md
├── requirements.txt
└── .gitignore

📈 Visualizations
<p align="center"> <img src="images/sales_by_region.png" alt="Average Revenue by Country" width="500"/> <br><em>Figure 1. Average revenue by country.</em> </p> <p align="center"> <img src="images/discount_effect.png" alt="Discount vs Revenue" width="500"/> <br><em>Figure 2. Relationship between discount and revenue.</em> </p> <p align="center"> <img src="images/gender_category_sales.png" alt="Revenue by Gender and Product" width="500"/> <br><em>Figure 3. Average revenue by gender and product.</em> </p> <p align="center"> <img src="images/revenue_distribution.png" alt="Revenue Distribution" width="500"/> <br><em>Figure 4. Distribution of revenue across all sales.</em> </p>


🧩 Results & Recommendations


Regional Insights: Countries with higher average revenue may represent key growth opportunities; consider targeted marketing.


Discount Strategy: Moderate discounts (10–20%) tend to increase revenue without heavily impacting margins.


Gender & Product Trends: Certain product categories perform better among specific demographics—optimize inventory accordingly.


Revenue Distribution: Right-skewed pattern indicates a few high-value transactions; suggests potential for premium-tier segmentation.



🧾 Requirements
pandas
numpy
scipy
scikit-learn
matplotlib
seaborn
jupyter


💡 Notes


All plots are saved in the images/ folder for GitHub display.


To regenerate visuals, run the visualization cells in the notebook.


Outputs are preserved for better viewing on GitHub.



✨ Author
Phani Vincent Gunti
Data Scientist | MSDS Candidate, Regis University

---



