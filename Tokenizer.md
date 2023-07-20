Reference: [official guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenizers.html)

Tokenizer: a function to break a stream of characters into tokens (small terms). It is like a split function accepting a delimiter as an argument.

For example, a `whitespace` tokenizer break a string into terms whenever it encounter a whitespace.

`This is fun` will be broken into `terms = ["This", "is", "fun"]`.


Tokenizer can be used to keep track of:
1. The order of the terms
2. The token type (`<ALPHANUM>, <HANGUL>, or <NUM>`)

These concepts will be discussed in the analyzer section.


What is being used at Intuit is N-gram tokenizer