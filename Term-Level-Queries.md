Used to search structured data for exact values (filtering). These queries are not analyzed.

Match the exact values, not supporting "contains" search. 

`this will be useful for categorized searching`?

## Example

```GraphQL
GET products/_search
{
  "query": {
    "term": {
      "name": "coffee"
    }
  }
}
```

Notice that the value for name will be search for the exact value in the inverted index. And also not that the value is lowercase since the analyzer is broken down the value of the name fields into words and lowercase them.

<strong>Therefore</strong>, it is recommended to not use term level queries with text field. 