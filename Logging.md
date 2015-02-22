Logging and [tracing](/olivere/elastic/wiki/Tracing) in Elastic is done on the client-level. A log file in Elastic captures requests (e.g. URL, status code, duration) as well as events like marking dead connections or updating nodes after [sniffing](/olivere/elastic/wiki/Sniffing).

This logs to standard output:

```go
client.SetLogger(log.New(os.Stdout, "ELASTIC ", log.LstdFlags))
```

If you want to log to a file, use something like this:

```go
file, err := os.OpenFile("elastic.log", os.O_RDWR|os.O_CREATE|os.O_APPEND, 0664)
if err != nil {
  panic(err)
}
client.SetLogger(log.New(file, "ELASTIC ", log.LstdFlags))
```
