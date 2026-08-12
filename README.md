# Customer Shopping Behavior Analysis 🛒📊

## Overview
This project is an end-to-end data analytics pipeline that explores and analyzes customer shopping behavior. It covers everything from raw data ingestion and exploratory data analysis (EDA) in Python, to data cleaning, database storage in PostgreSQL, and finally, visualization using a Power BI dashboard and an executive presentation generated via Gamma.

## Dataset
The analysis is based on the `customer_shopping_behavior.csv` dataset, which contains 3,900 customer transaction records. 
**Key features include:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount, Location, Review Rating, and Frequency of Purchases.

## Tools & Technologies 🛠️
* **Python**: Pandas (Data manipulation, EDA, Data Cleaning)
* **Database**: PostgreSQL, SQLAlchemy, psycopg2 (Data storage and querying)
* **Visualization**: Power BI (Interactive Dashboard)
* **Presentation**: Gamma (Executive summary slides)

## Project Steps 🚀
1. **Data Loading & EDA**: 
   * Loaded the raw dataset using Python and Pandas to analyze data distributions, descriptive statistics, and missing values.
2. **Data Cleaning & Feature Engineering**: 
   * Handled missing `Review Rating` values by imputing the median rating grouped by the respective item `Category`.
   * Standardized all column names to lowercase and replaced spaces with underscores for easier SQL querying.
   * Engineered a new `age_group` feature (Young Adult, Adult, Mid-aged, Senior) using quantile-based discretization.
   * Mapped categorical purchase frequencies (e.g., 'Weekly', 'Fortnightly') to a numeric `purchase_frequency_days` column.
   * Verified that `promo_code_used` perfectly matched `discount_applied` and dropped the redundant column to streamline the dataset.
3. **Database Integration**: 
   * Established a connection to a local PostgreSQL server using SQLAlchemy and uploaded the clean dataset to a dedicated `customer_behaviour` database.
4. **Dashboarding (Power BI)**: 
   * *(To be integrated)* Connected Power BI directly to the PostgreSQL database to build an interactive dashboard summarizing sales performance, demographics, and trends.
5. **Presentation (Gamma)**: 
   * *(To be generated)* Created a high-level, recruiter-friendly presentation summarizing key business insights using Gamma.

## Dashboard 📈
*(Note: Replace this section with a screenshot of your Power BI dashboard)*
The Power BI dashboard highlights:
* Total Revenue by Category and Season.
* Customer demographic breakdowns (Age Group & Gender).
* Purchase frequency and average order value insights.

## Key Results & Insights 💡
* **Data Quality**: Successfully cleansed 3,900 rows, dynamically handling missing reviews without losing valuable transaction data.
* **Customer Segmentation**: Divided the customer base into 4 distinct age groups, enabling highly targeted marketing strategies.
* **Process Optimization**: Identified and removed redundant data features, optimizing the database footprint.
* **Automated Pipeline**: Built a robust Python-to-PostgreSQL pipeline allowing for seamless updates to the dashboard as new data becomes available.

## How to Run 💻
1. **Prerequisites**: Ensure you have Python 3.x and PostgreSQL installed on your machine.
2. **Install Dependencies**:
   ```bash
   pip install pandas psycopg2-binary sqlalchemy
   ```
3. **Database Setup**: 
   * Create a PostgreSQL database named `customer_behaviour`.
   * Update the credentials (`username`, `password`, `host`, `port`) in the Jupyter Notebook to match your local PostgreSQL setup.
4. **Run the Code**: Execute all cells in the provided Jupyter Notebook (`.ipynb`) to clean the data and push it to the PostgreSQL database.
5. **View the Dashboard**: Open the Power BI `.pbix` file and refresh the data source to view the latest insights.
README.md
Displaying README.md.
