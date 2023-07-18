## What is Elasticsearch (ES)?

- is a distributed, open-source search and analytics engine for fast querying speed with multiple types of data. Helps with scalability and performance improvement.
> Layman Terms: ES is a database that stores, retrieves, and manages document-oriented and semi-structured data. Store and retrieve in JSON form

## Why use ES?

- Current problem: huge database faces a slow search speed. Relational db has a slow retrieval speed due to querying across multiple tables
- ES is a NoSQL DB. 
- Used for
    - Application Search
    - Website Search
    - Logging and log analytics
    - Geospatial data analysis and visualization
    - Business Analytics

More over, not only Elastic Search can enable searching algorithm, it can even create a summary (analysis) of your document
> This could be good for my personal application

## How does ES work?

1. Raw data will flow into ES from various sources.
2. The data is parsed, cleaned and processed by a data ingestion service before being indexed in the ES database
3. User can then queries. Also, Kibana offers powerful visualization tools

![image](https://github.com/truongductri01/general-tutorials/assets/58579187/da5096f7-c7ee-4fbc-9cce-141d48bbfcc5)


## Basic concepts of ES

1. Cluster: a group of servers that are managed together and offer searching capabilities across all of the servers
2. Near-Real-Time (NRT): there is a slight from time you index a document until the time it is searchable. `how to know when it is possible to be searched?`
3. Index: a collection of documents that have similar characteristics.
4. Node: a single server that holds some data and participates on the cluster's indexing and querying.
5. Shards: a subset of ducoments of an index. An index can be divided into many shards.


 