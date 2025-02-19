# Data Engineering Principles
The 3rd project in my exploration of data engineering, it hopes to deepen my data engineering fundementals, expand my toolkit and revise my existing data engineering skillset.

* **5 stages of pipelining**: As it turns out, the pipeline has at most 5 stages. `Collection` -> `Ingestion` -> `Storage` -> `Computation` -> `Consumption`.
    * This project will focus on **Ingestion** (Kafka) and the **storage** (CassandraDB) phase.
    * As an ELT/ETL orchestrator (AWS glue), airflow assists with >1 if not all of these stages.
    * The 5 stages are interchangeable and some of them may be removed.

* ELT vs ETL Pipelines
    * **ETL**: Best used for structured data, slower if dataset is large, best used for structured environment with heavy governance.
    * **ELT**: Best used for large datasets with large volumes, transformation is done within the warehouse itself.

* **[Data Processing Architectures](https://nexocode.com/blog/posts/lambda-vs-kappa-architecture/)**: In the grand scheme of things, businesses nowadays have 2 main types of infrastructure. Kappa and Lambda.
    * The completed project _**will not**_ fall under these 2 types as I have only covered the `ingestion` and `storage phase.` Leaving only a solid foundation. How the `computation` and `consumption` phase of the pipeline goes will then classify it under the 2 main architectures.
    * **Lambda**: Batch and stream processing, scalable and fault-tolerant but requires x2 processing logic and increased maintenance. Good for continuous data pipelining, IoT systems and real-time data processing.
    * **Kappa**: Stream-processing only, theoretically simpler but requires specialized skillset of distributed systems and stream processing. Good for real-time data processing but the strengths lie in lower maintenance.

  
![Pipeline Design, after stage 2](https://github.com/user-attachments/assets/e045b744-262b-4e8d-91dd-663879c4e5c9)
_Image generated with mermaidchart_  

## [Change Data Capture (CDC)](https://www.astronomer.io/blog/change-data-capture-in-apache-airflow-part-1/)


# [Star Schema](https://www.databricks.com/glossary/star-schema)
The simplest schema that many warehouses are built upon, it has a fact table at the core comprising of business "facts" (transaction details) and many dimension tables representing the points of a star.

* **Fact Table**: The central table in a star schema that stores the business facts, measurements, metrics, or events being analyzed. It typically contains foreign keys referencing the dimension tables.

* **Dimension Table**: A table in a star schema that stores descriptive attributes related to the facts.  Dimensions provide context for the facts (e.g., time, location, product, customer).

* **When to use**: When n to n relationships are involved, aggregation operations and large data volumes. (e.g. Warehouse management, transaction tracking, sales analysis)


# Data storage 

* **[Database vs Data Warehouse vs Data Lake](https://www.youtube.com/watch?v=-bSkREem8dM&t=200s)**
    * **Database**: Closely aligned with OLTP, it houses all incoming, highly detailed data. Likely relational DB
    * **Data Warehouse**: Closely aligned wth OLAP, houses summarized data coming from ETL pipelines. Always has historical data but not current due to dependency on ETL (can be managed by orchestration). Queries are generally faster than databases but schema is more rigid (thus planning is needed when using a warehouse).
    * **Data Lake**: A database designated to house any kind of data into it (Summarized or raw). Generally used for ML stuff.
