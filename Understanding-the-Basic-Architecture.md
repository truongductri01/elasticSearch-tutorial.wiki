A `node` is an instance of Kibana / Elastic Search.

A collection of `nodes` are called a `cluster`.


Having a `cluster` containing a single node might cause some issue with availability and scalability. Not an issue for development purpose.

`document`: JSON object containing desired data
Elastic search will store the document as index.

`index`: group documents together based on some common attributes.

Search query will run on `indicies`.