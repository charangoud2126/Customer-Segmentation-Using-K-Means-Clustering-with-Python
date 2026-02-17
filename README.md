# Customer Segmentation using K-Means Clustering

### Overview
Customer segmentation is a key technique in business analytics used to understand customer behavior and improve marketing effectiveness. This project applies K-Means Clustering, an unsupervised machine learning algorithm, to group customers based on purchasing patterns and income levels.

The primary objective of this project is to identify meaningful customer segments that enable businesses to design targeted marketing strategies, improve customer retention, and optimize resource allocation through data-driven decision-making.

### Business Problem
Retail and e-commerce organizations often treat all customers uniformly, which leads to inefficient marketing expenditure and reduced engagement. Without proper segmentation, businesses face several challenges:

Difficulty identifying high-value customers

Limited ability to personalize marketing campaigns

Lower customer retention and engagement

This project addresses these challenges by clustering customers into meaningful groups based on behavioral and financial patterns.

### Dataset Description
The dataset contains demographic and spending information of customers.

Features include:

Customer ID – Unique identifier
Gender – Customer gender
Age – Age of the customer
Annual Income (k$) – Yearly income of the customer
Spending Score (1–100) – Indicator of purchasing behavior
For clustering, the most relevant features used in this project are:
* Annual Income

* Spending Score

These features provide clear insights into customer purchasing behavior and enable effective segmentation.

### Methodology

This project follows a structured machine learning workflow:

1. Data loading and inspection

2. Data preprocessing and feature selection

3. Exploratory Data Analysis (EDA)

4. Determining the optimal number of clusters using the Elbow Method

5. Applying the K-Means clustering algorithm

6. Visualization of customer segments

7. Interpretation of business insights

### Model Used
#### K-Means Clustering

K-Means was selected for this project due to the following advantages:

Efficient and scalable for large datasets

Simple to implement and interpret

Highly effective for behavioral segmentation

Fast convergence and stable performance

### Results and Insights

The model successfully identified distinct customer segments, including:

High Income – High Spending (Premium customers)

High Income – Low Spending (Potential growth segment)

Low Income – High Spending (Impulse buyers)

Low Income – Low Spending (Low engagement segment)

Moderate Income – Moderate Spending (Average customers)

These insights help businesses tailor marketing strategies, improve customer targeting, and enhance decision-making.

### Business Impact

Customer segmentation enables organizations to better understand purchasing behaviors and design targeted marketing campaigns. Instead of applying generic strategies, businesses can focus on specific customer groups, leading to improved conversion rates and reduced marketing costs.

Segmentation also enhances strategic planning. Companies can identify high-value customers, optimize product placement, and forecast demand more accurately. Retailers and e-commerce platforms frequently use segmentation to personalize recommendations and improve customer engagement.

In the long term, segmentation contributes to improved customer retention, higher profitability, and a better overall customer experience. Data-driven decision-making allows organizations to operate more efficiently and remain competitive in rapidly evolving markets.

### Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

### Business Report 
https://www.scribd.com/document/999281711/Customer-Segmentation-Using-KMeans-Business-Report
