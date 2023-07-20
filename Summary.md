Pay attention to these concepts when using Elastic Search:
1. Optimistic Concurrency Control: utilize primary_term and seq_no to make sure no redundant update would be conducted.

2. You can interact with Elastic Search using a language API client (Java API Client, etc.) to make requests to Elastic Search server.