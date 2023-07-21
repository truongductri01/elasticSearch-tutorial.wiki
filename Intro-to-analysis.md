## Introduction to analysis

- sometimes referred to as text analysis
- only apply to text fields / values
- purpose: store data in data structures that are efficient for searching.
- `_source` object is not what ES use for searching

![image](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/cb2cc9a9-d8a5-49cf-a6f9-d1b82bdac02e)
1. Character filters: 
    - adds, removes, or changes characters
    - Can have multiple filters and they are applied in the order in which they appear
2. Tokenizers:
    - one analyzer can contains only / exactly 1 tokenizer
    - tokenizes a string (splits) into tokens
    - characters may be stripped as part of tokenization (like remove whitespace, etc.)
3. Token filters:
    - receive the output of the tokenizer as input
    - add, remove or modify tokens
    - an analyzer can have many token filters and are applied in the order in which they appear
    - example (lowercase filter) 

We can build a custom version of any part of an analyzer.

A standard analyzer.

![image](https://github.com/truongductri01/elasticSearch-tutorial/assets/58579187/81ccd80f-6afa-45a9-b2d4-f47754b47da2)


## Analyze API

`_analyze` endpoint with `POST` method
```
POST _analyze
{
  "text": "hello world, this is tri", 
  "analyzer": "standard"
}
```

and the response is:
```
{
  "tokens": [
    {
      "token": "hello",
      "start_offset": 0,
      "end_offset": 5,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "world",
      "start_offset": 6,
      "end_offset": 11,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "this",
      "start_offset": 13,
      "end_offset": 17,
      "type": "<ALPHANUM>",
      "position": 2
    },
    {
      "token": "is",
      "start_offset": 18,
      "end_offset": 20,
      "type": "<ALPHANUM>",
      "position": 3
    },
    {
      "token": "tri",
      "start_offset": 21,
      "end_offset": 24,
      "type": "<ALPHANUM>",
      "position": 4
    }
  ]
}
```


We can define the parts of the analyzer explicitly (this will help use build a custom analyzer):
```
POST _analyze
{
  "text": "hello world 3", 
  "char_filter": [],
  "tokenizer": "standard",
  "filter": ["lowercase"]
}
```

with the response:
```
{
  "tokens": [
    {
      "token": "hello",
      "start_offset": 0,
      "end_offset": 5,
      "type": "<ALPHANUM>",
      "position": 0
    },
    {
      "token": "world",
      "start_offset": 6,
      "end_offset": 11,
      "type": "<ALPHANUM>",
      "position": 1
    },
    {
      "token": "3",
      "start_offset": 12,
      "end_offset": 13,
      "type": "<NUM>",
      "position": 2
    }
  ]
}
```