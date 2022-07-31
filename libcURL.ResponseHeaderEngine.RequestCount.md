# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine).RequestCount

## Method Signature
```xojo
 Function RequestCount() As Integer
```

## Remarks
A single transfer might consist of a series of HTTP requests, for example redirects or multi-stage authentication. This method returns the number of requests that were made during the previous transfer. See also: the `RequestIndex` parameter to the other methods of this class.