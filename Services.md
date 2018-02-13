Services are the functional units that enable you to interact with Elasticsearch. To invoke a service, you need to have a [client](/olivere/elastic/wiki/Client) first.

Services usually come with a variety of methods to prepare the query and a `Do` function to execute it against the
Elasticsearch REST interface and return a response. Here is an example of the `IndexExists` service that checks if a given index already exists.

```go
exists, err := client.IndexExists("twitter").Do(context.Background())
if err != nil {
    // Handle error
}
if !exists {
    // Index does not exist yet.
}
```

## Services

* [Create an index](/olivere/elastic/wiki/CreateIndex)
* [Delete an index](/olivere/elastic/wiki/DeleteIndex)
* [Check existence of an index](/olivere/elastic/wiki/IndexExists)
* [Ping a node](/olivere/elastic/wiki/Ping)
* [Determine Elasticsearch version](/olivere/elastic/wiki/ElasticsearchVersion)
* [List index names](/olivere/elastic/wiki/IndexNames)
* [Index a document](/olivere/elastic/wiki/Index)
* [Get a document](/olivere/elastic/wiki/Get)
* [Update documents](/olivere/elastic/wiki/Update)
* [Flush](/olivere/elastic/wiki/Flush)
* [Search](/olivere/elastic/wiki/Search)
* [Bulk indexing](/olivere/elastic/wiki/BulkIndex)
* [Bulk processor](/olivere/elastic/wiki/BulkProcessor)

 