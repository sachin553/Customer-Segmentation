# Customer Segmentation App

## Project Overview

The **Customer Segmentation App** is a machine learning project that groups customers into different segments based on their purchasing behavior, income, spending habits, and shopping activities.

The project uses **K-Means Clustering**, an unsupervised machine learning algorithm, to identify customer groups. A user-friendly web application is developed using Streamlit, allowing users to enter customer details and predict their customer segment.

## Project Objectives

- Analyze customer purchasing behavior.
- Identify different customer segments.
- Understand customer spending patterns.
- Group customers based on income and shopping activities.
- Predict customer segments using a trained K-Means model.
- Build an interactive application using Streamlit.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm used to divide customers into clusters based on similarities in their characteristics.

The project uses a trained K-Means model and a StandardScaler to process customer information before predicting the cluster.

## Dataset Description

The project uses a customer segmentation dataset containing 2,240 customer records and 29 original columns.

Important customer attributes include:

- Customer Age
- Income
- Recency (days since last purchase)
- Product Spending
- Number of Web Purchases
- Number of Store Purchases
- Number of Web Visits
- Customer Education
- Marital Status
- Household Information

## Data Preprocessing

The following preprocessing activities are performed in the Jupyter Notebook:

1. Load the customer dataset using Pandas.
2. Check dataset structure and information.
3. Identify and remove missing values.
4. Convert customer registration dates into datetime format.
5. Calculate customer age.
6. Calculate total children.
7. Calculate total customer spending.

## Application Features

The Streamlit application allows users to enter:

- Age
- Income
- Total Spending
- Number of Web Purchases
- Number of Store Purchases
- Number of Web Visits per Month
- Recency (Days Since Last Purchase)

After entering the details, users can click the **Predict Segment** button to receive the predicted customer cluster.

## Project Structure

```text
Customer-Segmentation-App/
│
├── Analysis_Model.ipynb
│
├── customer_segmentation.csv
│
├── segmentation.py
│
├── kmeans_model.pkl
│
├── scaler.pkl
│
├── requirements.txt
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Customer-Segmentation-App
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run segmentation.py
```

### 5. Open the Application

Streamlit will provide a local URL in your terminal. Open that URL in your browser to use the application.

## Requirements

Create a `requirements.txt` file containing:

```text
streamlit
pandas
numpy
scikit-learn
joblib
matplotlib
seaborn
jupyter
```

## Expected Output

The application predicts a customer cluster based on the information entered by the user.

The predicted result is displayed in the Streamlit application.

The cluster numbers represent the customer groups identified by the trained K-Means model.

## Business Applications

- Targeted Marketing Campaigns
- Customer Relationship Management
- Personalized Product Recommendations
- Customer Retention Strategies
- Understanding Customer Purchasing Behavior
- Improving Marketing Decisions

## Conclusion

This project demonstrates how machine learning can be used to understand customer behavior and identify meaningful customer segments. By combining data preprocessing, K-Means clustering, and Streamlit, the project provides an interactive solution for customer segmentation and business decision-making.

## Author
Sachin Yadav

**Sachin Yadav**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Machine Learning
