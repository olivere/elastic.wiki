Health checks are procedures run periodically in every [client](/olivere/elastic/wiki/Client). The purpose of a health check is to identify dead nodes/connections or bring them back to life after some downtime.

By default, health checks are run every 60 seconds. However, you can set a different interval via `elastic.SetHealthcheckInterval(...)` when creating a new client.

```go
client, err := elastic.NewClient(elastic.SetHealthcheckInterval(5 * time.Second))
```

You can also disable health checks altogether, although this might not be a good idea in production.

```go
client, err := elastic.NewClient(elastic.SetHealthcheck(false))
```

Health checks play together with [sniffing](/olivere/elastic/wiki/Sniffing) and [requests](/olivere/elastic/wiki/Requests).
