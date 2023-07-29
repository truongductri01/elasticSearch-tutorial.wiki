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

With this, if the query is found in the field of video.channelTitle, the score will be double. 
In this query, the relevance score of each field will be calculated and the highest one will be used.

We can also add a `tie_breaker` number to the query, which will take the score of the field (which is not the one with the highest value) and multiply with that number to get the final score

![intuit udemy com_course_elasticsearch-complete-guide_learn_lecture_36514056](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/83547670-8703-4ed8-abd6-7c2e9d23ebc2)
