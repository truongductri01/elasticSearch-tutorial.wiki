## Creating and deleting indices:

Simply delete an indices with `DELETE /index_name`


Create an index with the following syntax:
```elastic search
PUT /<index_name>
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 2
  }
}
```

The JSON format is for manually configure the settings of the index. It is recommended to stick to the default setting (no need for json file) when code a production version

## Indexing Documents

To add a document: `POST /<index_name>/_doc` with a formatted json

Example query:
```
POST /products/_doc
{
  "name": "Coffee",
  "price": 64,
  "in_stock": 10
}
```

This query will return:

```
{
  "_index": "products",
  "_id": "rmApa4kBIcuFVjGFtmiM",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 3,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

Since our setting declare that we want 2 shards with 2 replicas and the document is added to a replica, there is just 1 copy of it.

We can even give a document a desired id using the `PUT` method:
```
PUT /products/_doc/100
{
  "name": "Toast",
  "price": 64,
  "in_stock": 10
}
```

## Retrieve the document by ID

This assume that we know the document's ID. We can learn about more complex search later.

```
GET /<index_name>/_doc/<id>
```


## Update documents:

```
POST /<index_name>/_update/<id>
{
  "doc": {
    "in_stock": 3,
    "tags": ["electronics"]
  }
}
```

`why use POST here instead of PUT?`

The field which is already exist will be updated why the field that has not been defined will be added.

Actually, Documents in elastic search is immutable. We do not modified a document, we replaced it completely. We get the desired documents and replace it completely with the new value of the fields. Therefore, we use `POST` method.