The `IndexExists` service checks if an index exists.

```go
// Check if the index called "twitter" exists
exists, err := client.IndexExists("twitter").Do()
if err != nil {
    // Handle error
}
if !exists {
    // Index does not exist yet.
}
```
