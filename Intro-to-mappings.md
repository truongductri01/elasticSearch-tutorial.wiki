Define how a document is stored and indexed.

There are 2 ways mappings: explicit (manually define the type of the field ourselves) vs dynamic mapping (system define)


We will have to use mappings to configure how the field in the document gets analyzed and indexed


```graphql

PUT vidnote-1
{
  "settings": {
    "index.max_ngram_diff": 10,
    "analysis": {
      "analyzer": {
        "test1": {
          "type": "custom",
          "tokenizer": "ngram",
          "filter": [
            "lowercase"
          ]
          
        }
      },
      "tokenizer": {
        "ngram": {
          "type": "ngram",
          "min_gram": 1,
          "max_gram": 3,
          "token_chars": [
            "letter",
            "digit",
            "whitespace"
          ]
        }
      }
    }
  },
  "mappings": {
      "properties": {
        "note": { 
          "type": "text" ,
          "analyzer": "test1",
          "term_vector": "with_positions_offsets"
        },  
        "video.channelTitle": {
          "type": "text",
          "analyzer": "test1",
          "term_vector": "with_positions_offsets"
        },
        "video.title": {
          "type": "text",
          "analyzer": "test1",
          "term_vector": "with_positions_offsets"
        }
      }
    }
}
```
