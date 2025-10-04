# Lab 17: Building a Data Lake on AWS S3 with Glue & Athena

## Overview

This lab guides participants through the process of building a basic data lake on AWS using Amazon S3 for storage, AWS Glue for data cataloging and ETL, and Amazon Athena for querying. This demonstrates fundamental skills in data engineering, enabling the storage, processing, and analysis of large datasets in a cost-effective and scalable manner.

## Technologies Used

*   Amazon S3 (Simple Storage Service)
*   AWS Glue (Data Catalog, Crawlers, ETL Jobs)
*   Amazon Athena
*   AWS IAM (Identity and Access Management)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand the concept and architecture of a data lake.
*   Configure an S3 bucket to serve as a data lake storage layer.
*   Use AWS Glue Crawlers to discover data schemas and populate the Glue Data Catalog.
*   Query data stored in S3 using Amazon Athena with standard SQL.
*   (Optional) Perform basic data transformation using AWS Glue ETL jobs.
*   Manage IAM permissions for data lake components.

## Lab Structure

```
.gitignore
README.md
data/
└── raw_data.csv  # Example raw data file
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with appropriate permissions to create S3 buckets, Glue resources, Athena queries, and IAM roles.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/17-aws-data-lake-s3-glue-athena.git
    cd 17-aws-data-lake-s3-glue-athena
    ```
4.  **Prepare Sample Data:** Place a sample CSV or JSON file (e.g., `raw_data.csv`) into the `data/` directory. This file will represent your raw data for the data lake.

## Lab Tasks

### Task 1: Create S3 Data Lake Buckets

*   Create two S3 buckets:
    *   `your-data-lake-raw`: For storing raw, untransformed data.
    *   `your-data-lake-processed`: For storing processed or curated data (optional, for ETL).
*   Upload your `raw_data.csv` file to the `your-data-lake-raw` bucket.

### Task 2: Configure AWS Glue Data Catalog and Crawler

*   Create an IAM role for AWS Glue that has permissions to access S3 and Glue services.
*   Create an AWS Glue Crawler:
    *   Specify the `your-data-lake-raw` S3 bucket as the data source.
    *   Point it to a new database in the Glue Data Catalog (e.g., `mydatalake_db`).
*   Run the Glue Crawler. Observe how it discovers the schema of your `raw_data.csv` and populates the `mydatalake_db` with a table.

### Task 3: Query Data with Amazon Athena

*   Navigate to Amazon Athena in the AWS Console.
*   Select `mydatalake_db` as your database.
*   Run a simple `SELECT * FROM your_table_name LIMIT 10;` query to verify data access.
*   Write and execute more complex SQL queries to extract insights from your data (e.g., `GROUP BY`, `ORDER BY`, `WHERE` clauses).

### Task 4: (Optional) AWS Glue ETL Job

*   Create an AWS Glue ETL job (e.g., Python Spark) that reads data from `your-data-lake-raw`, performs a simple transformation (e.g., filtering rows, adding a new column), and writes the processed data to `your-data-lake-processed`.
*   Run the ETL job and verify the processed data in the target S3 bucket.
*   Create another Glue Crawler for the `your-data-lake-processed` bucket to catalog the transformed data.

## Expected Outcome

By the end of this lab, you will have a functional data lake environment where raw data is stored, cataloged, and queryable using standard SQL. Your `README.md` should include details of your S3 bucket setup, Glue Crawler configuration, and example Athena queries with their results. Screenshots or CLI output demonstrating successful data ingestion and querying are highly recommended.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

