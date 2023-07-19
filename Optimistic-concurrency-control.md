Prevent overwriting documents due to concurrent operations

Scenarios that overwriting happen:
- Multiple customers check out the same product at the same time and call the function update on the in_stock, which makes the value overlap

Old way: using document versioning

New way: instead of just calling POST <index>/_update/<doc_id> what we can do is calling: POST <index>/_update/<doc_id>?if_primary_term=<number>&if_seq_no=<number> to ensure that the document will only get updated if the versions match.

Exmaple:

Running: `GET products/_doc/uGAra4kBIcuFVjGFp2jc` returns
```
{
  "_index": "products",
  "_id": "uGAra4kBIcuFVjGFp2jc",
  "_version": 1,
  "_seq_no": 6,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "name": "Coffee",
    "price": 64,
    "in_stock": 10
  }
}
```


And calling 
```
POST products/_update/uGAra4kBIcuFVjGFp2jc?if_primary_term=1&if_seq_no=6
{
  "doc": {
    "in_stock": 9
  }
}
``` 
will return:

```
{
  "_index": "products",
  "_id": "uGAra4kBIcuFVjGFp2jc",
  "_version": 2,
  "result": "updated",
  "_shards": {
    "total": 3,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 36,
  "_primary_term": 2
}
```

Now if the POST query is called again, an error should appear:

```
{
  "error": {
    "root_cause": [
      {
        "type": "version_conflict_engine_exception",
        "reason": "[uGAra4kBIcuFVjGFp2jc]: version conflict, required seqNo [6], primary term [1]. current document has seqNo [36] and primary term [2]",
        "index_uuid": "xeE7BLFCTL-ZVPnqaIZYug",
        "shard": "0",
        "index": "products"
      }
    ],
    "type": "version_conflict_engine_exception",
    "reason": "[uGAra4kBIcuFVjGFp2jc]: version conflict, required seqNo [6], primary term [1]. current document has seqNo [36] and primary term [2]",
    "index_uuid": "xeE7BLFCTL-ZVPnqaIZYug",
    "shard": "0",
    "index": "products"
  },
  "status": 409
}
```
