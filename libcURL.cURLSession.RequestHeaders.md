# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).RequestHeaders

## Property declaration
```realbasic
 Dim RequestHeaders As libcURL.RequestHeaderEngine
```

## Remarks
Returns a reference to a [RequestHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine) instance.

## Syntax example
```realbasic
  Dim curl As New cURLClient
  curl.RequestHeaders.SetHeader("X-Example-Header", "Example Value") ' sets a header
  curl.RequestHeaders.SetHeader("Accept", "text/html") ' overrides the default Accept header
  curl.RequestHeaders.RemoveHeader("X-Example-Header") ' clears a header by name
  curl.RequestHeaders.Reset() ' clears all headers and resets defaults
```