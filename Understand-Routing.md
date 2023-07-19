Understand this will help answer these questions:
1. How does ElasticSearch know where to store documents?
2. How are documents found once they have been indexed?

`Routing` is the process of resolving shards for documents

Simple formula: `shard_num = hash(_routing) % num_primary_shards` with `_routing` is the document id. With this, ES can quickly determine which shard to search for the correct document.

The routing strategy can be customized based on usage desire.
The default strategy try to ensure the documents are distributed evenly.



