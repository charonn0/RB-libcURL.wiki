# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).RequestHeaders

## Method signature
```vbnet
 Function RequestHeaders() As libcURL.RequestHeaderEngine
```

## Remarks
Returns a reference to a [RequestHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine) instance.

## Syntax example
```vbnet
  Dim curl As New cURLClient
  Call curl.RequestHeaders.SetHeader("X-Example-Header", "Example Value") ' sets a header
  Call curl.RequestHeaders.SetHeader("Accept", "text/html") ' overrides the default Accept header
  Call curl.RequestHeaders.RemoveHeader("X-Example-Header") ' clears a header by name
  Call curl.RequestHeaders.Reset() ' clears all headers and resets defaults
```