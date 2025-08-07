# AI Exploration 3

## News

* GWDG AI summit in September 2025
* various updates of open models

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

* how to evaluate quality

### MCP

Expose the catalog as a research tool to a MCP host. That could be a desktop application.

> Who uses a desktop LLM client?

May help, if adapters could be implemented to different search engines and
catalogs. "VerbundMCP"

### RAG

A paradigm to combine search over documents and LLM.

* ragweed, mediarep example, local LLM, haystack


## OCR

* https://huggingface.co/spaces/davanstrien/ocr-time-capsule

> What is huggingface?


## Limites of AI

### Potemkin understanding

> The key is to note that the benchmarks used to test LLMs—such as AP exams—are
> also those used to test people. However, this raises an implication: these
> benchmarks are only valid tests if LLMs misunderstand concepts in ways that
> mirror human misunderstandings. Otherwise, success on benchmarks only
> demonstrates potemkin understanding: the illusion of understanding driven by
> answers irreconcilable with how any human would interpret a concept. -- [https://arxiv.org/pdf/2506.21521](https://arxiv.org/pdf/2506.21521)

...

> ... benchmarks designed for humans are only valid tests for LLMs if the space of
LLM misunderstandings is structured in the same way as the space of human
misunderstanding ...


### ARC (abstraction and reasoning challenge)

* https://arcprize.org

![](static/v2-example.png)
