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

## [Change Data Capture (CDC)](https://www.astronomer.io/blog/change-data-capture-in-apache-airflow-part-1/)


### Star Schema

![Pipeline Design](https://github.com/user-attachments/assets/3f87e6bc-b7ea-4d15-a276-59af0ad70f1c)
_Image generated with mermaidchart_    

# Data storage 

* **[Database vs Data Warehouse vs Data Lake](https://www.youtube.com/watch?v=-bSkREem8dM&t=200s)**
    * **Database**: Closely aligned with OLTP, it houses all incoming, highly detailed data. Likely relational DB
    * **Data Warehouse**: Closely aligned wth OLAP, houses summarized data coming from ETL pipelines. Always has historical data but not current due to dependency on ETL (can be managed by orchestration). Queries are generally faster than databases but schema is more rigid (thus planning is needed when using a warehouse).
    * **Data Lake**: A database designated to house any kind of data into it (Summarized or raw). Generally used for ML stuff.