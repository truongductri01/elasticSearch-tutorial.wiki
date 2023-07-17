Start ElasticSearch and Kibana.

In the Dev tool, we can run a request to retrieve our cluster's health:
`GET _cluster/health`, with `_cluster` as the API and `health` as the command. Kibana will automatically configure the request path as this is similar to sending a REST request.

Another API can be used is `_cat` stand for Compact and Aligned Text. We can request details about our node: `GET _cat/nodes?v` with v is for more details. Without `v`, the return value will have no heading which is not so informative
![image](https://github.com/truongductri01/general-tutorials/assets/58579187/84bb27cc-280a-4ba6-961b-a79810843747)

We can also use `_cat` to list out the indices: `GET _cat/indicies`