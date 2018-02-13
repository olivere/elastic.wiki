Elastic is used in production with [various versions of Elasticsearch](https://www.elastic.co/downloads/elasticsearch). It is tested with the current and previous major versions (5.6.7 at the time of this writing for elastic v5 and 6.2.1 for elastic v6). Older versions should run fine, and Elasticsearch is quite stable between minor versions with regards to its endpoints and JSON structure.

Elastic is not an official client but it tries to be a good citizen. It uses many of the characteristics of the official clients (e.g. sniffing the cluster, keeping track of dead nodes, retrying requests automatically etc).

Regarding Go, I focus on the current version (1.9.4 at the time of writing). On [Travis](https://travis-ci.org/olivere/elastic), we automatically test with the current stable Go version (1.9.4 as of now) and tip.
