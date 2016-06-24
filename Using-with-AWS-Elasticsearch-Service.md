When creating an Elastic client, you can [specify an `*http.Client` to use](https://github.com/olivere/elastic/wiki/HttpTransport) instead of the default client.

Since the release of **v1.2.0** of the [AWS SDK for Go](https://github.com/aws/aws-sdk-go) (June 23rd, 2016), signing generic `*http.Request` instances has become much easier. A [wrapper for standard Go `*http.Client` instances](https://github.com/sha1sum/aws_signing_client) has been written that allows outgoing requests to Amazon Elasticsearch Service (or any other service) to be signed before the request is sent.

To install the package, simply `go get github.com/sha1sum/aws_signing_client`

## Example Usage

```go
import (
  "github.com/aws/aws-sdk-go/aws/signer/v4"
  "github.com/aws/aws-sdk-go/aws/credentials"
  "github.com/sha1sum/aws_signing_client"
  "gopkg.in/olivere/elastic.v3"
)

func newElasticClient(creds *credentials.Credentials) (*elastic.Client, error) {
  signer := v4.NewSigner(creds)
  awsClient, err := aws_signing_client.New(signer, nil, "es", "us-east-1")
  if err != nil {
    return nil, err
  }
  return elastic.NewClient(
    elastic.SetURL("https://my-aws-endpoint.us-east-1.es.amazonaws.com"),
    elastic.SetScheme("https"),
    elastic.SetHttpClient(awsClient),
    elastic.SetSniff(false), // See note below
  )
}
```

## Sniffing

AWS Elasticsearch Service occasionally does not return the node details needed by Elastic for [sniffing](https://github.com/olivere/elastic/wiki/Sniffing) purposes. You can try leaving sniffing enabled, but if you find that `ErrNoClient` errors are cropping up unexpectedly upon client creation, you may want to disable it. [Health checks for the cluster](https://github.com/olivere/elastic/wiki/Healthcheck) should still operate as normal.