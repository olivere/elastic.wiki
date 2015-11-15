Elastic is used in production with [various versions of Elasticsearch](https://www.elastic.co/downloads/elasticsearch). It is tested with the current and previous minor versions (1.6 and 1.7 at the time of this writing for elastic v2 and 2.0 for elastic.v3). Older versions should run fine, and Elasticsearch is quite stable with regards to its endpoints and JSON structure.

Elastic is not an official client, but it generally tries to be a good citizen. It uses many of the characteristics of the official clients (e.g. sniffing the cluster, keeping track of dead nodes, retrying requests automatically etc).

Regarding Go, I focus on the current version (1.5.1 at the time of writing). On [Travis](https://travis-ci.org/olivere/elastic), we automatically test with the current stable Go version (1.5.1 as of now) and tip.
