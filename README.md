# NEW_HOME_PROPERTY_PROJECT
🏡 New Home Property Analysis with Snowflake
📌 Project Overview

This project demonstrates how I set up a cloud-based data warehouse using Snowflake, imported a CSV dataset containing property data, created structured tables, and performed analytical queries to extract insights. The final work was version-controlled and published on GitHub.

🛠️ Step 1: Creating a Database in Snowflake

I began by logging into my Snowflake account and creating a new database to store the property data.

CREATE DATABASE property_24;

📥 Step 2: Importing the CSV File into Snowflake
Uploading the File to a Stage

I uploaded the CSV file into Snowflake using an internal stage:

CREATE Table from file;

Then I uploaded the file via the browse from my local machine.

🔍 Step 3: Data Exploration and Queries

After successfully loading the dataset, I performed 20 different SQL queries to analyze the property data. These queries helped uncover trends and insights such as pricing patterns, location comparisons, and property characteristics.

Example Queries:

-- 1. Display all properties in the database

SELECT * FROM "PROPERTY_24"."PUBLIC"."NEW_HOME_PROPERTY" LIMIT 1000;

  --2. Show only the CITY, PROVINCE, and PROPERTY_PRICE columns.
  
  SELECT CITY, PROVINCE, PROPERTY_PRICE
  FROM "PROPERTY_24"."PUBLIC"."NEW_HOME_PROPERTY"
  
--3. Properties with more than 3 bedrooms

SELECT * FROM properties WHERE bedrooms > 3;

  --4. List all distinct provinces in the table.

  SELECT DISTINCT PROVINCE
  FROM "PROPERTY_24"."PUBLIC"."NEW_HOME_PROPERTY"

  --5. Find all properties located in Gauteng.

SELECT * FROM "PROPERTY_24"."PUBLIC"."NEW_HOME_PROPERTY"
WHERE PROVINCE = 'Gauteng';
(Additional queries were created to reach a total of 20)

📊 Step 4: Insights Gained

Through these queries, I was able to:

Identify the most expensive and affordable areas
Analyze how property size affects pricing
Compare property distributions across different cities
Understand trends in bedrooms and bathrooms vs price

🚀 Step 5: Pushing the Project to GitHub

After completing the analysis:

I initialized a Git repository:

git clone

Added all project files:

git add .

Committed the changes:

git commit -m "Snowflake new home property analysis"

Connected to GitHub and pushed the repository:
git push -u origin main

✅ Conclusion

This project showcases the end-to-end process of:

Setting up a Snowflake database
Importing structured data from a CSV file
Writing SQL queries for data analysis
Version controlling and sharing the project on GitHub

It demonstrates practical skills in cloud data warehousing, SQL, and data analysis workflows.
