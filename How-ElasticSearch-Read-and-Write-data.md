## How ES read data

Instead of reading from the primary shards - which might make a share overload with request, ElasticSearch apply an algorithm called `Adaptive replica selection` (ARS) in order to choose what seems to be the best replica to conduct the read request.


## How ES write data

Write request will always write to the primary shard. The primary shard will then forward the operation to the replicas for the updates.

This is why ES is just a `Near real time` searching tools since it might take a while for the write operation to complete and all replicas are updated.

### What if write operation to replicas fail?
1. There are 2 replica A and B. The write operation is completed successfully on A but the primary shut down. Then if B is promoted to be the primary shard then A and B will not have the same data state.

## Error handling with ES

<strong>Primary terms and sequence numbers</strong>

- Primary terms (_primary_term): help distinguish between the old and new primary shards. Is a counter of how many times primary shard has changed.
- Sequence number (_sequence_number): a counter which get incremented for each write operation. Enable ES to order write operations.

These data can help ES recover data on primary shard fails.

This might not be feasible for large size data.

<strong>Global and local checkpoints</strong>

For large data, ES use checkpoints. They are essentially sequence numbers.

