The `DeleteIndex` services allows you to drop an index.

```go
// Delete an index
ctx := context.Background()
deleteIndex, err := client.DeleteIndex("twitter").Do(ctx)
if err != nil {
    // Handle error
    panic(err)
}
if !deleteIndex.Acknowledged {
    // Not acknowledged
}
```
