What we have seen so far are updating. We now want to completely replace one document with another.

```
PUT products/_doc/101
{
  "name": "Testing",
  "price": 100
}

GET products/_doc/101
```

The old contents of the document with id 101 will be replace completely