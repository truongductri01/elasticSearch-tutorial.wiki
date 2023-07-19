Upserts: conditionally update or insert a document based on whether it already exist

It is recommended to hit the `_update` endpoint when running this since we might update the document if it exist.

```
POST products/_update/101
{
  "script": {
    "source": "ctx._source.in_stock++"
  },
  "upsert": {
    "name": "Blender",
    "price": 399,
    "in_stock": 5
  }
}

GET products/_doc/101
```

If we run the `POST` request for the first time, the `in_stock` value will still be set to 5. If we run it the second time, not it get scripted update and the `in_stock` value is set to 6.