# Data Engineering Principles
The 3rd project in my exploration of data engineering, it hopes to deepen my data engineering fundementals, expand my toolkit and revise my existing data engineering skillset.

* **5 stages of pipelining**: As it turns out, the pipeline has at most 5 stages. `Collection` -> `Ingestion` -> `Storage` -> `Computation` -> `Consumption`.
    * This project will focus on **Ingestion** (Kafka) and the **storage** (CassandraDB) phase.
    * Airflow does not fall under any of these stages, but is seen as an ETL/ELT tool. (Kind of like AWS Glue)
    * The 5 stages are interchangeable and some of them may be removed.

* ELT vs ETL Pipelines
    * **ELT**: Best used for structured data, slower if set is large, best used for structured environment with heavy governance.
    * **ETL**: Best used for large datasets with large volumes, transformation is done within the warehouse itself.

* **[Database vs Data Warehouse vs Data Lake](https://www.youtube.com/watch?v=-bSkREem8dM&t=200s)**
    * **Database**: Closely aligned with OLTP, it houses all incoming, highly detailed data. Likely relational DB
    * **Data Warehouse**: Closely aligned wth OLAP, houses summarized data coming from ETL pipelines. Always has historical data but not current due to dependency on ETL (can be managed by orchestration). Queries are generally faster than databases but schema is more rigid (thus planning is needed when using a warehouse).
    * **Data Lake**: A database designated to house any kind of data into it (Summarized or raw). Generally used for ML stuff.

* **[Data Processing Architectures](https://nexocode.com/blog/posts/lambda-vs-kappa-architecture/)**: In the grand scheme of things, businesses nowadays have 2 main types of infrastructure. Kappa and Lambda.
    * The completed project _**will not**_ fall under these 2 types as I have only covered the `ingestion` and `storage phase.` Leaving only a solid foundation. How the `computation` and `consumption` phase of the pipeline goes will then classify it under the 2 main architectures.
    * **Lambda**: Batch and stream processing, scalable and fault-tolerant but requires x2 processing logic and increased maintenance. Good for continuous data pipelining, IoT systems and real-time data processing.
    * **Kappa**: Stream-processing only, theoretically simpler but requires specialized skillset of distributed systems and stream processing. Good for real-time data processing but the strengths lie in lower maintenance.

![Pipeline Design](https://github.com/user-attachments/assets/3f87e6bc-b7ea-4d15-a276-59af0ad70f1c)
_Image generated with mermaidchart_    

***
# Apache Kafka
The core of kafka is that it is a fault-tolerant software that distributes incoming data streams into multiple 'topics' (partitions) throughout multiple machines by way of a pub-sub system and kafka 'topics'.

* **Topics**:
* **Pub-sub**:
* **Message brokers**:

Insert image of Kafka topic design here

***
# CassandraDB
Cassandra is a database with high-write performance, scalability and fault-tolerance due to the absence of traditional locks/transactions, an underlying log-structured merge trees

* **Fault-tolerance**:
* **Clustering**:
* **Snitches**:

Remember to include images of CQL design and stuff.

***
# Docker

## Volumes


## Commands
* `docker compose up -d`: Builds, creates and runs the containers in the background (detached mode) due to the -d flag.
* `docker compose start [Service Name]`: Runs the current container/service
* `docker compose stop [Service Name]`: Stops the current container/service

### Cassandra-Docker commands
* `docker exec -it <cluster_name> cqlsh`: Access the CQL query shell
* `docker exec -it <cluster_name> status`: See the cluster status
* `docker exec -it <cluster_name> status`: See the cluster information (storage details and stuff)
