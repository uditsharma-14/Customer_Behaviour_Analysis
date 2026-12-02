# Customer Sales Behaviour Analysis

An end-to-end data analytics project exploring customer purchasing
behaviour, sales performance, product preferences, and customer segments
using Python, MySQL, and Power BI.

## Project Overview

The project uses a customer shopping behaviour dataset to prepare and
analyse customer-level purchase information. Python is used for data
inspection, cleaning, feature engineering, and loading the prepared data
into MySQL. SQL queries answer business questions, while Power BI
presents key metrics and patterns in an interactive dashboard.

## Tools & Technologies

-   **Python** --- data preparation and analysis
-   **Pandas** --- data manipulation and cleaning
-   **NumPy** --- numerical operations
-   **Jupyter Notebook** --- analysis workflow
-   **MySQL** --- storing and querying the cleaned dataset
-   **SQLAlchemy / PyMySQL** --- connecting Python to MySQL
-   **Power BI** --- interactive dashboard and visual reporting

## Project Workflow

1.  Loaded the customer shopping dataset into Pandas.
2.  Inspected the dataset using `head()`, `info()`, `describe()`, and
    missing-value checks.
3.  Filled missing review ratings using the median review rating within
    each product category.
4.  Standardised column names and renamed the purchase amount field.
5.  Created age groups using quartiles and converted purchase-frequency
    labels into day values.
6.  Removed the redundant `promo_code_used` column after checking its
    relationship with `discount_applied`.
7.  Loaded the cleaned data into a MySQL database.
8.  Used SQL queries to answer business questions.
9.  Built an interactive Power BI dashboard to explore customer and
    sales metrics.

## SQL Analysis

The SQL script includes analysis of:

-   Revenue by customer gender
-   Customers who used discounts and spent above the average purchase
    amount
-   Five products with the highest average review ratings
-   Average purchase amount by shipping type
-   Average spending and total revenue by subscription status
-   Discount usage percentage by product
-   New, returning, and loyal customer segments
-   Top three most-purchased products within each category
-   Subscription status among repeat buyers
-   Revenue contribution by age group

## Power BI Dashboard

The dashboard includes KPI cards and visuals for customer count, average
review rating, average purchase amount, subscription status
distribution, revenue by product category, customer count by category,
revenue by age group, and customer count by age group. Slicers allow
exploration by subscription status, gender, product category, and
shipping type.

## Repository Contents

  -----------------------------------------------------------------------------------
  File                                            Description
  ----------------------------------------------- -----------------------------------
  `customer_shopping_behaviour_analysis.ipynb`    Python data cleaning, feature
                                                  engineering, and MySQL workflow

  `customer_shopping_behaviour_project_sql.sql`   SQL queries for business analysis

  `customer sales behaviour dashboard.pbix`       Power BI dashboard file

  `screenshots/`                                  Dashboard screenshots (add this
                                                  folder if you want to display
                                                  images in the README)
  -----------------------------------------------------------------------------------

## How to Use

1.  Download or clone this repository.
2.  Open the notebook in Jupyter Notebook or JupyterLab.
3.  Install the required Python packages: `pandas`, `numpy`,
    `sqlalchemy`, `pymysql`, and `mysql-connector-python`.
4.  Update the dataset file path in the notebook to match where your CSV
    is stored.
5.  Create the MySQL database and configure your own connection
    credentials before running the database cells.
6.  Run the SQL script in MySQL Workbench.
7.  Open the `.pbix` file in Power BI Desktop.

**Note:** The source CSV dataset is not included in this repository
unless added separately. The notebook expects a customer shopping
behaviour CSV file.

## Author

**Udit Sharma**\
B.Tech Computer Science Engineering\
**Project Domain:** Data Analytics
