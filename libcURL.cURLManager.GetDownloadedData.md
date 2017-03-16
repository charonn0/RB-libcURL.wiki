# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).GetDownloadedData

## Method Signature
```vbnet
 Function GetDownloadedData() As String
```

## Return value
A string containing the downloaded data from the most recent transfer, if any. If a `Writeable` object was passed to the [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Perform) method then downloaded data is written to the object directly and `GetDownloadedData` will return an empty string.
