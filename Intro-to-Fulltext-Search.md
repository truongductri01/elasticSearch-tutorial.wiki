Fulltext search is what we want since we want to search for a specific context containing a word

```
POST vidnote-1/_search
{
  "query": {
    "match": {
      "note": "sony"
    }
  }
}
```

It can be used to search for multiple phrases:

```
POST vidnote-1/_search
{
  "query": {
    "match": {
      "note": {
          "query": "at sony",
          "operator": "and"
    }
  }
}
```

`"operator": "and"` will make sure to search for the term containing both `at` and `sony`

