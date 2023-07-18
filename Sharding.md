### Idea behind Elastic Search

Originally, our architecture is set up simply to store the data sent from client to the database and conduct simple query request.

![Screenshot 2023-07-18 at 11 51 05 AM](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/fdc4b7c4-fda5-409d-828e-d7509a2aced2)

However, traditional database (like PostgresQL) does not offer functionality to run complex analytic or search query which are desired by the customers. Then it comes to using Apache Lucene since it offers a document index query to do the searching and analysis.

![Screenshot 2023-07-18 at 11 54 02 AM](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/d7e98d88-2a7d-4050-8217-9f375d7b9f7a)

This works fine since Lucene maintain a DataStructure called `inverted index` which maps a specific search work (template) with the documents containing them which will then return the searching results really fast.

After a while, we want to scale the system to serve more users. More query is sent and a single instance of Lucene can not handle all read and write request without getting slow down. Especially, in order to acquire a fast search, we need to be able to split the document into categories. It helps with searching but not with adding new documents.

A single instance of Lucene is no longer sufficient for our use case. We can scale it horizontally by adding more instances. With this, in order to maintain the consistency and efficiency, when every a search query is sent, we need to search for all documents among all instances as each instance will maintain an index mapping to just some distinguished documents.


![Screenshot 2023-07-18 at 11 58 34 AM](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/0e6b93ef-0886-42f8-b5d7-449178e09a60)


This might not be the best option since we do not want an analysis service to handle all the load balancing or searching query. That is when we need to create a new component to maintain all the instances and conduct the search query, then merge them and return single response to the service

![image](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/a6fa04f4-9466-4293-a8b4-30fa56bff833)

And that is the beginnings of elastic search

![image](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/a274dba3-d2b0-42a5-a858-23294034f247)




