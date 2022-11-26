# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).GetDownloadedData

## Method Signature
```realbasic
 Function GetDownloadedData() As String
```

## Return value
A string containing the downloaded data from the most recent transfer, if any. If a `Writeable` object was passed to the [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform) method then downloaded data is written to the object directly and `GetDownloadedData` will return an empty string.
