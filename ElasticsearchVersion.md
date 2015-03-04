The `ElasticsearchVersion` shortcut returns the Elasticsearch version of a specific node.

```go
version, err := client.ElasticsearchVersion("http://192.168.1.10")
if err != nil {
    // Handle error
    panic(err)
}
fmt.Printf("Elasticsearch version %s", version)
```
