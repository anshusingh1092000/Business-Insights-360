

# Business Insights 360

# Project Overview
AtliQ Hardware is growing rapidly in the recent years, and they have decided to implement the data analytics using PowerBi in their company for the first time to surpass their competitors in the market and to make data driven decisions. This project is hoped to give answers to the questions of stakeholder in terms all the aspects like finance, sales, marketing and supply chain

# Tools Used
- SQL
- PowerBi Desktop
- Excel
- DAX language
- DAX studio (for optimizing the report)

# Power BI Procedures
- What are all the questions should be asked before staring the project
- Creating calculated columns
- Creating measure using DAX language
- Data modeling
- Using Bookmarks to switch between two visuals
- Page navigation with buttons
- Using divide function to prevent zero division errors
- Creating date table using m language
- Dynamic titles based on the applied filters
- Using KPI indicators
- Conditional formatting the values in visuals using icons or background color
- Data validation techniques
- PowerBi services
- Publishing reports to PowerBi services
- Setting up personal gateway to set up the auto refresh of data
-PowerBi App creation
-Collaboration, workspace, access permissions in PowerBi services

# Key Business Questions
- What is the objective of building this PowerBi dashboard?
- In what terms the success of this project will be measured?
- What will be time dead-line of the project?
- do the stakeholders expecting pre-view before the actual release?
- What are all the hopes stakeholders have out of this project?
- what are all fears the stakeholder have in terms of building this dashboard?
- Who are all will be using this dashboard and for what purpose?
- what are all expectation the stakeholders have, by the completion of this project?
- What can go wrong while building this project?
- what are all the resources/ data needed to build this dashboard?
- is there any inputs from stakeholders in terms of design and views of the dashboard?

# Dataset Overview
Understanding what data is available will be more helpful while doing analysis. before jumping on to the analysis get good understanding of what are data available.

Dimension table : It will have the static data like details of customer and products

Fact table : It will have the data about the transactions

- gdb041:
  - dim_customer
    - 27 distinct markets (ex India, USA, spain)
    - 75 distinct customers thorough out the market
    - 2 types of platforms
      - Brick & Motors - Physical/offline store
      - E-commerce - Online Store (Amazon, flipkart)
    - Three channels
      - Retailer
      - Direct
      - Distributors
  - dim_market
     - 27 distinct markets (ex India, USA, spain)
     - 7 sub-zones
     - 4 regions
      - APAC
      - EU
      - NA
      - LATAM
  - dim_product
    - Divisions
      - P & A
       - Peripherals
       - Accessories
     - PC
       - Notebook
       - Desktop
     - N & S
       - Networking
       - Storage
    - There are 14 different categories, Like Internal HDD, keyboard
    - There are different variants available for the same product
  - fact_forecast_monthly
    - This table is used to forecast the customer’s need in advance, which can help in
    - Higher customer satisfaction
    - Reduced cost in warehouses for storage purpose
    - The table is denormalized by data engineering team, as it is a data warehouse which is aimed to be used for analytical work.
    - All the date of the month will be replaced by the start date of the month
    - It will have all the column names and in the end it will have the forecast quantity need of the customer
  - fact_sales_monthly
    - This table is more or less is same as fact_forecase_monthly table, but the last column has the value of sold quantity instead of forecast value.
- gdb056
  - freight_cost
     - This table has details of travel cost and other cost for each market with fiscal year
  - gross_price
     - Has the details of gross prices with product code
  - manufacturing_cost
     - Has the details of manufacturing cost with product code with year
  - Pre_invoice_dedutions
     - Has the details of pre invoice deductions percentage for each cutomer with year
  - Post_invoice_deductions
     - Post invoice deductions and other deductions details

# Importing data into PowerBi
As the database is MySQL in this project, we need to import the datasets from Mysql database to PowerBi by providing the Database access credential.

# Data Model
<img width="1362" height="711" alt="Screenshot 2026-12-27 110301" src="https://github.com/user-attachments/assets/d1e721aa-0f5b-49cf-a7e6-ad6dc093d85a" />


# Dashboard

# Home Page
<img width="1332" height="745" alt="Screenshot 2026-12-27 110849" src="https://github.com/user-attachments/assets/d7e5e139-401d-4790-a879-690bbd27b373" />



# Info Page
<img width="1332" height="742" alt="Info Page" src="https://github.com/user-attachments/assets/97ca0ba4-d2f4-4320-ba40-0d0226a5e5d5" />

# Finance View

<img width="1260" height="706" alt="Finance View+00-00-00 000-00-00-12 800" src="https://github.com/user-attachments/assets/5bc38eb9-ce11-4270-9cf5-d70adec4282a" />


# Marketing View

<img width="1260" height="706" alt="Marketing+00-00-00 000-00-00-10 433" src="https://github.com/user-attachments/assets/405e4e2f-6a59-4f84-89d8-7f9f05429c0d" />


# Sales View

<img width="1260" height="706" alt="Sales View+00-00-00 000-00-00-13 533" src="https://github.com/user-attachments/assets/5075f872-0f6a-4967-93a9-06e7d6882714" />


# Supply Chain View

<img width="1260" height="706" alt="Supply chain+00-00-00 000-00-00-14 570" src="https://github.com/user-attachments/assets/3504790c-e950-42f2-b5df-8afae17b4b3a" />


# Executive View

<img width="1260" height="706" alt="Executive+00-00-00 000-00-00-14 700" src="https://github.com/user-attachments/assets/5ec25c6d-3a0c-448e-85fe-b2d8555dd684" />

# Support

<img width="1331" height="745" alt="Support" src="https://github.com/user-attachments/assets/1335b2cb-8e15-4554-bc0d-016a8a1c5287" />

















  
  
  
