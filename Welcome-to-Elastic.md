# Welcome to Elastic

Elastic is an [Elasticsearch](http://www.elasticsearch.org/) client for the [Go](http://golang.org/) programming language.

## Status

Elastic is used in production with [various versions of Elasticsearch](http://www.elasticsearch.org/downloads/). It is tested with the current and previous minor versions (1.3.9 and 1.4.4 at the time of this writing). Older versions should run fine, and Elasticsearch is quite stable with regards to its endpoints and JSON structure.

Elastic is not an official client, but it generally tries to be a good citizen. It uses many of the characteristics of the official clients (e.g. sniffing the cluster, keeping track of dead nodes, retrying requests automatically etc).

Regarding Go, I focus on the current version (1.4.2 at the time of this writing). On [Travis](https://travis-ci.org/olivere/elastic), we automatically test with the previous version (1.3. now), the current version (1.4 now), and tip.

## Philosophy

We have certain guiding principles about the philosophy of Elastic. Those are not set in stone, but provide general guidance.

1. Elasticsearch has many many features, roughly 100 endpoints and 600 JSON structures at the time of writing this. They are implemented as required, but I might make a few mistakes on the way. Forgive me.
2. I love pull requests. I really do. However, please read the [contribution guidelines](https://github.com/olivere/elastic/blob/master/CONTRIBUTING.md) first. When implementing an API endpoint, make it complete, and provide tests.
3. [Elasticsearch: The Definite Guide](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/index.html) is a nice introduction to Elasticsearch in general ([buy the book](http://shop.oreilly.com/product/0636920028505.do)). The [official documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index.html) doesn't cover all subtleties, but is rather good, too.
4. The [official JSON API specification](https://github.com/elasticsearch/elasticsearch/tree/master/rest-api-spec) is your friend. Use it. When in doubt, consult the [Java API](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/_talking_to_elasticsearch.html#_java_api) and [its source code](https://github.com/elasticsearch/elasticsearch/tree/master/src/main/java/org/elasticsearch).

