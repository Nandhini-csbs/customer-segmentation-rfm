# Customer Segmentation Using RFM Analysis and K-Means Clustering

## Project Overview
This project focuses on customer segmentation using purchasing behaviour and transaction data. It applies RFM (Recency, Frequency, Monetary) analysis and K-Means clustering to identify groups of customers based on their purchasing patterns.

An interactive Power BI dashboard is developed to visualize customer segments and provide insights into customer behaviour.

## Project Objectives
- Analyze customer purchasing behaviour.
- Calculate Recency, Frequency, and Monetary values.
- Apply K-Means clustering to segment customers.
- Evaluate clustering performance using the Silhouette Score.
- Build an interactive Power BI dashboard.
- Identify useful patterns to support business decisions.

## Methodology

### 1. Data Preparation
- Loaded and inspected the sales dataset.
- Checked missing values and duplicate records.
- Prepared customer-level transaction data.

### 2. RFM Analysis
Three metrics were calculated:
- **Recency:** Number of days since the customer's most recent purchase.
- **Frequency:** Number of distinct orders placed by the customer.
- **Monetary:** Total spending by the customer.

### 3. Customer Segmentation
- Applied logarithmic transformation to RFM features.
- Standardized the features using StandardScaler.
- Applied K-Means clustering.
- Evaluated different cluster counts using the Silhouette Score.

**Selected number of clusters:** 2  
**Best Silhouette Score:** 0.3540

## Dashboard Features
The Power BI dashboard contains two pages:

### Page 1 – Customer Segmentation
- Total Customers
- Total Orders
- Total Revenue
- Average Spending
- Customer Segment Distribution
- Revenue by Customer Segment
- Customer Recency vs. Monetary Analysis

### Page 2 – Customer Insights
- Customer Purchase Frequency
- Customer Recency Analysis
- Customer Spending Distribution
- Customer-level RFM summary table

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Microsoft Power BI

## Project Structure

```text
Customer-Segmentation/
├── Dataset/
├── Notebook/
├── Dashboard/
├── README.md
└── requirements.txt
```

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.
5. Open the Power BI `.pbix` file to explore the dashboard.

## Outcome
The project demonstrates how RFM analysis and K-Means clustering can be used to understand customer purchasing behaviour and how interactive dashboards can communicate customer insights effectively.