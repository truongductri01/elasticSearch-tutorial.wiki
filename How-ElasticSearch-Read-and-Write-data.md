## How ES read data

Instead of reading from the primary shards - which might make a share overload with request, ElasticSearch apply an algorithm called `Adaptive replica selection` (ARS) in order to choose what seems to be the best replica to conduct the read request.


## How ES write data

Write request will always write to the primary shard. The primary shard will then forward the operation to the replicas for the updates.