[Aliases](https://www.elastic.co/guide/en/elasticsearch/reference/1.7/indices-aliases.html) are a nice feature of Elasticsearch to give a set of indices a unique name, the alias. Operations on the alias are automatically executed on all indices of that alias. Indices can also be atomically added and removed from the alias. So aliases give you a lot of freedom to implement interesting features, e.g. for [time-based data](https://www.elastic.co/guide/en/elasticsearch/guide/current/time-based.html).

Use the following snippet to list all indices of an alias.

```go
// IndexNamesByAlias returns a list of index names that are
// associated by the given aliasName.
func IndexNamesByAlias(aliasName string) ([]string, error) {
  res, err := client.Aliases().Index("_all").Do(context.Background())
  if err != nil {
    return nil, err
  }
  return res.IndicesByAlias(aliasName), nil
}
```
