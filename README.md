# Customer Segmentation and Retention Analysis

Customer segmentation using RFM analysis and K-Means clustering, followed by repeat purchase analysis and Power BI dashboard development.

## 📊 Project Overview
This project analyses customer purchase behaviour to identify different customer groups and understand repeat purchase behaviour. Based on the findings, retention strategies are suggested to increase repeat purchases.

## 🛠️ Tools Used
- Python (Pandas, Scikit-learn, Matplotlib, numpy)
- Jupyter Notebook
- Power BI


## 📁 Data Source
- Brazilian E-Commerce Dataset by Olist (Kaggle)

## 🔍 Methodology
1. **Data Cleaning:** Missing values and duplicates removed
2. **RFM Analysis:** Calculated Recency, Frequency and Monetary for each customer
3. **K-Means Clustering:** Customers grouped into segments using K-Means
4. **Repeat Purchase Analysis:** Analysed Repeat Purchase Rate, One-Time Customers and New Customers
5. **Dashboard:** Built an interactive Power BI dashboard

## 👥 Customer Segments
| Segment | Percentage |
|---|---|
| Lost / Low-Value | 45.2% |
| Dormant Big Spenders | 34.5% |
| Recent Customers | 17.3% |
| Champions | 3.0% |

- **Lost / Low-Value (45.2%):** Largest group. Low spending and not bought for a long time.
- **Dormant Big Spenders (34.5%):** Spent high before, but not active now. High potential to win back.
- **Recent Customers (17.3%):** Recently joined / recently bought customers.
- **Champions (3.0%):** Smallest group, but buy often and spend the most.


## 📈 Key Findings
- Almost half of the customers (45.2%) are Lost / Low-Value customers
- Champions are only 3.0%, but they are the most valuable group
- 34.5% are Dormant Big Spenders - they already spent a lot, so win-back offers can bring them back
- Only 17.3% are Recent Customers, so new customer conversion needs improvement
- Most customers are One-Time Customers, Repeat Purchase Rate is low

## ▶️ How to Run
1. Open `Notebooks/` folder
2. Open the `.ipynb` file in Jupyter Notebook
3. Run all cells
