The `Delete` service removes a document from an index.

```go
// Delete tweet with specified ID
res, err := client.Delete().
    Index("twitter").
    Type("tweet").
    Id("1").
    Do()
if err != nil {
    // Handle error
    panic(err)
}
if res.Acknowledged {
    fmt.Print("Document deleted from from index\n")
}
```
