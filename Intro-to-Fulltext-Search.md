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