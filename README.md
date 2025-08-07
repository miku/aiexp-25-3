# AI Exploration 3


## LLM and Index

### SOLR

* SOLR has dense vector search:
  [](https://solr.apache.org/guide/solr/latest/query-guide/dense-vector-search.html),
[Neural Information
Retrieval](https://www.microsoft.com/en-us/research/wp-content/uploads/2017/06/fntir2018-neuralir-mitra.pdf)

This needs a way to turn metadata into embeddings (one-time operation).

At query time, the embedding needs to be calculated for the query and then
could be matched against the index/dense vector fields.

Questions:

* how different would this be from [more like this](https://solr.apache.org/guide/solr/latest/query-guide/morelikethis.html)?
* computational effort at query time

![](static/embed-request-timing.png)

