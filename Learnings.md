# Data Engineering Principles
The 3rd project in my exploration of data engineering, it hopes to deepen my data engineering fundementals, expand my toolkit and revise my existing data engineering skillset.

* **5 stages of pipelining**: As it turns out, the pipeline has at most 5 stages. Collection -> Ingestion -> Storage -> Computation -> Consumption.
    * This project will focus on **Ingestion** (Kafka) and the **storage** (CassandraDB) phase.
    * Airflow does not fall under any of these stages, but is seen as an ETL/ELT tool. (Kind of like AWS Glue)
    * The 5 stages are interchangeable and some of them may be removed.

* **Data Processing Architecture**: In the grand scheme of things, businesses nowadays have 2 main types of infrastructure. Kappa and Lambda.
    * The completed project at the moment will not fall under these 2 types as I have only covered the ingestion and storage phase. This project acts more like a solid foundation.

Insert Pipeline design here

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