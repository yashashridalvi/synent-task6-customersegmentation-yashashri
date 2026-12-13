# Customer Segmentation & Behavioural Intelligence

## Project Overview
This project applies unsupervised machine learning to segment mall customers based on annual income and spending behaviour.

The objective is to identify customer groups with similar characteristics and provide actionable insights that can support targeted marketing, customer engagement and loyalty strategies.

## Business Problem
Retail businesses often use similar marketing strategies for all customers. However, customers have different income levels and spending behaviours.

This project uses K-Means clustering to identify customer segments and help businesses understand their customer base more effectively.

## Dataset
**Mall Customer Segmentation Dataset**

The dataset contains customer-level information, including:
- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- K-Means Clustering
- StandardScaler
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Feature selection
5. Feature scaling using StandardScaler
6. Optimal cluster selection using the Elbow Method and Silhouette Score
7. K-Means model development
8. Cluster visualization and profiling
9. Business insights and recommendations

## Model Evaluation
The project uses:
- Elbow Method to examine within-cluster sum of squares.
- Silhouette Score to assess cluster separation.

**Selected number of clusters:** To be updated after analysis.

**Final Silhouette Score:** To be updated after model execution.

## Key Findings
To be updated based on the actual cluster profiles and visualizations.

## Business Recommendations
Potential recommendations include:
- Premium loyalty programmes for high-income, high-spending customers.
- Personalized promotions for high-income, low-spending customers.
- Value-based offers for customers with lower income and spending.
- Targeted engagement campaigns for moderate-spending customers.

Final recommendations will be based on the observed customer segments.

## Project Structure
- `data/`: Original dataset
- `notebooks/`: Analysis and model development
- `visuals/`: Generated charts
- `outputs/`: Cluster assignments, profiles and saved model files

## How to Run
1. Clone the repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Place the dataset in the `data/` folder.
4. Open `notebooks/customer_segmentation.ipynb`.
5. Run all notebook cells.

## Conclusion
This project demonstrates how unsupervised machine learning can identify customer groups based on behavioural characteristics and translate analytical results into practical marketing recommendations.
