We can search a query on multiple fields:

```graphql
POST vidnote-1/_search
{
  "query": {
    "multi_match": {
      "query": "sony",
      "fields": ["note", "video.channelTitle"]
    }
  }
}
```


We can use a `^` character to increase the weight of the relevance score when the query is found in a field

``` graphql

POST vidnote-1/_search
{
  "query": {
    "multi_match": {
      "query": "sony",
      "fields": ["note", "video.channelTitle^2"]
    }
  }
}
```

With this, if the query is found in the field of video.channelTitle, the score will be double. This can help us define the order we want to see the result to be returned.