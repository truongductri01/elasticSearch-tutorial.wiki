There are many ways to conduct a search

1. URI searches: the query is passed as parameter in the url. Just support simple query functions, not as diverse as the 2nd option.
2. Query DSL (domain specific language): supported by Elastic Search and is recommended to be used.

## Get all

```GraphQL
GET products/_search
{
  "query": {
    "match_all": {}
  }
}
```