# End-to-End-Ravenstack-Churn-Analysis

Building an end-to-end Date WareHouse with PostgreSQL, using an comprehensive ETL process, data modelling and a churn analysis.


## Executive Summary


We have found that churn is not a main concern as our calculations guided us toward revenue growth and a high customer retention rate (~ 98-99%). However, customer churn rate only plays a small part as we can see our downfall rates are slightly higher. To reduce customer revenue churn rate I suggest the following:



### Building the Data Warehouse

#### Objective 

To develop a data warehouse with PostgreSQL to analyze churn and retention within customer subscriptions for RavenStack using data-driven business decisions.

#### Specifications

The main objective of is to develop an end-to-end ELT Pipeline to transform raw data into a structured dataset for a churn analysis.

The pipeline will follow the Medallion Architecture:
1. **Bronze Layer:** Load the raw dataset into PostgreSQL and keeping the original data
2. **Silver Layer:** Clean, and standardize the data to ensure consistency.
3. **Gold Layer:** Create analytical views using dimension and fact tables to support churn, cohort and customer retention analysis.

<img width="1259" height="655" alt="image" src="https://github.com/user-attachments/assets/39cab4ff-e1cd-4efe-a92b-56e3e5cc6e87" />

#### Bronze Layer

The Bronze Layers acts as the first procedure to load data into the created tables. The data was loaded using PostgreSQL without an transformations or normalization, keeping the original data.

**Implementation:**
 - Created empty tables for all Ravenstack tables to prepare for loading
 - Used PostgreSQL to insert all data into their respective tables
 - Developed a PL/pgSQL stored procedure for data ingestion

**Outcome:**
The Bronze Layer provide the foundation of data without, and transformations for later cleaning, transforming and eventually analyzing.

<img width="848" height="534" alt="image" src="https://github.com/user-attachments/assets/67177f7d-2a54-4f4f-b251-0ef11eaedbd1" />

 
#### Silver Layer

The Silver Layer acts as the procedure to transform and normalize the data from the bronze layer

**Implementatiton**
 - Standardized text using TRIM, INICAP, UPPER and LOWER
 - Converted date fields to the appropriate date formats
 - Converted number field to the appropriate data type
 - Converted True and False values to boolean fields
 - Utilized Truncate and Insert statements to load the cleaned tables
 - Added metadata
 
 **Outcome:**
 
The Silver Layer procedure transformed, cleaned and standardized the dataset to prepare for analytical processing and data modelling for the Gold Layer.

 <img width="1112" height="568" alt="image" src="https://github.com/user-attachments/assets/781e1d8d-6f7e-4dba-92bc-eea1b1c6aa9b" />

#### Gold Layer

The Gold Layer is the last layer to normalize a transform data using the Silver Layer resulting in views. These views will be business ready for analyzing results to help with business decisions.

**Implementation**
- Create views for churn rate calculations, subscriptions etc
- Implemented Constellation Schema for database structuring
- Used the silver layer to create structured fact and dim tables

**Outcome:**

The Gold layer procedures were to normalize and to use silver data tables to create fact and dim views, preparing for aggregations either through Dax or PostgreSQL.

<img width="1045" height="563" alt="image" src="https://github.com/user-attachments/assets/bded7466-1ae8-441b-921c-2a18eab2298d" />

### Aggregating Results

### Objective

To use the prepared Gold views to aggregate the data to help find revenue customer churn rates and downgrade rates. We will use this data to learn more about undervalued features, bugged features and churn/downsell reasons. To reduce both churn and downgrade rates.

#### Questions

- Why are customers leaving or downgrading their subscriptions?
- What features cause churn/downsell?
- Can we predict churn through customer activity?

#### Aggregations

The aggregations are solely views created by the gold layer to find customer churn rates and revenue customer churn rates. We will use these tables to find solutions to our downgrading problem within our SAAS, by looking through customer factors.

#### Results

We have found that from initial review there is little churn, with steady growth. However, we lose most of our revenue based on churn from downsell (downgrading subscriptions).

<img width="1345" height="761" alt="image" src="https://github.com/user-attachments/assets/9f2c8abf-3eb6-4ec1-b7d6-d1f5fb7e6b62" />


We can see that nearing the end of the year we have a steady growth in subscribers with an increase in growth nearing closer to the end of 2024. From our metrics we see that our churn mmr (loss of accounts), however we see our downsell MMR towers over our customer churn mrr by 2901%. There for we would need to retain our customers within our own subscription plans. We want to reduce any form of downgrades.

This would change our goals from fighting churn to retain our subscribers to either say in their plan or to upgrade. In addition to retaining customers, we should also focus on customer growth by targeting industries and countries.


<img width="1335" height="750" alt="image" src="https://github.com/user-attachments/assets/a96faf1b-1378-4e87-aad2-fec311b50ceb" />

From this dash we can easily observe the gap between US and the rest of countries. There is a clear divide when we factor in revenue, therefore I suggest we should focus on advertising

<img width="1345" height="742" alt="image" src="https://github.com/user-attachments/assets/8d04ba1f-0ba0-44a6-a3a6-e8f5803dffbc" />




## Licensing

This dataset is fully synthetic and distributed under a permissive MIT-like license.

You may use or remix it for learning, research, or portfolio purposes.

**All rights to this dataset belong to River @ Rivalytics.**

