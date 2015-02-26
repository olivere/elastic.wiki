Elastic enables you to use your own decoder for deserializing JSON data as received from Elasticsearch. Set your own decoder when creating a new client via `elastic.SetDecoder(...)`.

Here is an example:

```go
// CountingDecoder needs to implement the elastic.Decoder interface.
type CountingDecoder struct {
  dec json.Decoder
  N int64
}

func (d *CountingDecoder) Decode(data []byte, v interface{}) error {
  atomic.AddInt64(&d.N, 1)
  return json.NewDecoder(bytes.NewReader(data)).Decode(v)
} 

...
client, err := elastic.NewClient(elastic.SetDecoder(&CountingDecoder{}))
```
