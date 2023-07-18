### Idea behind Elastic Search

Originally, our architecture is set up simply to store the data sent from client to the database and conduct simple query request.

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/fdc4b7c4-fda5-409d-828e-d7509a2aced2" width="25%"/>

However, traditional database (like PostgresQL) does not offer functionality to run complex analytic or search query which are desired by the customers. Then it comes to using Apache Lucene since it offers a document index query to do the searching and analysis.

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/d7e98d88-2a7d-4050-8217-9f375d7b9f7a" width="50%"/>

This works fine since Lucene maintain a DataStructure called `inverted index` which maps a specific search work (template) with the documents containing them which will then return the searching results really fast.

After a while, we want to scale the system to serve more users. More query is sent and a single instance of Lucene can not handle all read and write request without getting slow down. Especially, in order to acquire a fast search, we need to be able to split the document into categories. It helps with searching but not with adding new documents.

A single instance of Lucene is no longer sufficient for our use case. We can scale it horizontally by adding more instances. With this, in order to maintain the consistency and efficiency, when every a search query is sent, we need to search for all documents among all instances as each instance will maintain an index mapping to just some distinguished documents.

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/0e6b93ef-0886-42f8-b5d7-449178e09a60" width="50%"/>


This might not be the best option since we do not want an analysis service to handle all the load balancing or searching query. That is when we need to create a new component to maintain all the instances and conduct the search query, then merge them and return single response to the service

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/a6fa04f4-9466-4293-a8b4-30fa56bff833" width="25%"/>

And that is the beginnings of elastic search

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/a274dba3-d2b0-42a5-a858-23294034f247" width="25%"/>


The process of running elastic search creating a node. And the instances of Lucene managed by that node are called shards. Node is like the UI for conducting the query while shards maintain the data and are scalable units

### Potential problems

1. Physical machine running out of resources: Maintaining a huge amount of Lucene instances can affect the server since they will all consume the resources of the center.
2. If the server got shut down or down for some reasons, nothing can be conducted, not the search or documents write. We need prepare for this and allow it to happen without affecting the functionality of the application.

These can be solved by distributing the shards into multiple servers. `but how can we still keeping track of where the data is for searching?`.

When one server goes down, there are still some data to search for and places to add new data in. `this mean the new data might fall into categories not optimized for searching and the data returned might not be sufficient!`

We do not want the node (server) to works individually. We want to allow them to communicate with each other. 

`Cluster` is a way of grouping the nodes and allowing them to communicate with each other.

If we just search on the nodes that are up, we will just get partial result, we want a complete one, we can backup the offline shard with a shard in another node.

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/ad18cf23-6455-466f-bdff-0aaf2d2c231d" width="50%"/>

Replicas of the shards are store on the different nodes (the rule is enforced to make sure no replica stay in the same node as the primary shard). The information about the shards and replicas can be stored in the cluster state. 

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/3aba55ac-d833-4bfd-b59c-b6b6a477be5f" width="50%"/>

When the primary shard is off, the replica will be promoted into becoming the primary shard

<img src="https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/4c926978-e012-4e4a-9f60-f34d1de525a1" width="50%"/>

This require a good transport layer allowing the nodes to communicate with each other to immediately know when some of the nodes are down.

`so we have to keep replicating data among all replicas? will this slow down the data?`

We can create new group of shards to store a completely new dataset. The details about which data is being stored by which shard will again be stored in the cluster state


