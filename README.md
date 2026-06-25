Data Cleaning & Preparation Project
Project Overview

This project was completed as part of the DecodeLabs Data Analytics Internship – Project 1. The objective was to clean and prepare a raw retail sales dataset by identifying and resolving common data quality issues before analysis. The project emphasizes the importance of data integrity, ensuring that datasets are accurate, consistent, and ready for further analysis.

Objective

The primary goal of this project is to demonstrate fundamental data cleaning techniques by:

Identifying and handling missing values
Detecting and removing duplicate records
Validating unique identifiers
Standardizing data formats
Detecting potential outliers
Verifying data consistency and quality
Preparing a clean dataset suitable for analysis
Dataset Information
Dataset Type: Retail Sales Transactions
Total Records: 1,200
Total Features: 14
File Format: Microsoft Excel (.xlsx)
Features Included
Order ID
Order Date
Customer ID
Product
Quantity
Unit Price
Total Price
Shipping Address
Payment Method
Order Status
Tracking Number
Coupon Code
Referral Source
Customer Information
Tools & Technologies
Python
Pandas
NumPy
Matplotlib
Jupyter Notebook
Microsoft Excel
Git & GitHub
Project Workflow
1. Data Loading
Imported the Excel dataset using Pandas.
Inspected the dataset structure and column information.
2. Data Inspection

Performed an initial assessment by checking:

Dataset dimensions
Data types
Missing values
Duplicate records
Summary statistics
3. Data Cleaning

The following quality checks were performed:

Checked for missing values across all columns
Verified duplicate rows
Confirmed unique Order IDs
Standardized text formatting
Validated date formats
Checked numeric columns for consistency
Inspected outliers using the Interquartile Range (IQR) method and boxplots
4. Data Validation

After cleaning, the dataset was validated by confirming:

No duplicate records
Correct data types
Properly formatted dates
Valid numerical values
Dataset ready for analysis
Key Findings
No duplicate records were found.
Order IDs were unique across the dataset.
The CouponCode column contained missing values, which were retained because they represent orders where no promotional code was used.
Date fields were correctly formatted.
Numeric columns were validated for consistency.
Outlier detection was performed to identify unusually high or low values for review.
Repository Structure
Data-Cleaning-Project/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── notebook/
│
├── images/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
How to Run the Project
Clone the repository:
git clone https://github.com/Tolaisaiah/DecodeLabs-Internship-Data-Cleaning-Project-1
Navigate to the project directory:
cd Data-Cleaning-Project
Install the required libraries:
pip install -r requirements.txt
Open the Jupyter Notebook:
jupyter notebook
Run all notebook cells sequentially.
Project Outputs
Cleaned Excel Dataset
Jupyter Notebook containing the complete data cleaning workflow
Data validation results
Outlier analysis
Visualizations (Boxplots)
Skills Demonstrated
Data Cleaning
Data Validation
Data Quality Assessment
Missing Value Analysis
Duplicate Detection
Outlier Detection
Exploratory Data Analysis (EDA)
Python Programming
Pandas
Git Version Control
GitHub Documentation
Future Improvements

Future enhancements to this project may include:

Automated data quality reporting
Advanced outlier treatment techniques
Data quality scoring
Interactive dashboards using Power BI or Tableau
Author

Isaiah Tolulope Tola

Aspiring Data Analyst

GitHub: https://github.com/Tolaisaiah
LinkedIn: linkedin.com/in/isaiah-tola-7b35b1336
Acknowledgements

This project was completed as part of the DecodeLabs Data Analytics Internship (Project 1: Data Cleaning & Preparation) and demonstrates industry-standard practices for preparing raw datasets for reliable analysis.