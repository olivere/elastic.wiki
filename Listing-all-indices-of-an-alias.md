Aliases are a nice feature of Elasticsearch to give a set of indices a unique name, the alias. Operations on the alias are automatically executed on all indices of that alias. Indices can also be atomically added and removed from the alias. So aliases give you a lot of freedom to implement interesting features, e.g. [time boxing]().

Use the following snippet to list all indices of an alias.

```go
// IndexNamesByAlias returns a list of index names that are
// associated by the given aliasName.
func IndexNamesByAlias(aliasName string) ([]string, error) {
  res, err := client.Aliases().Index("_all").Do()
  if err != nil {
    return nil, err
  }
  return res.IndicesByAlias(aliasName), nil
}
```
