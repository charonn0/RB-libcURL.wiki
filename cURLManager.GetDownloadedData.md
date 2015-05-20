#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).GetDownloadedData

##Method Signature
```vbnet
 Function GetDownloadedData() As String
```

##Return value
A string containing the downloaded data from the most recent transfer, if any. If a `Writeable` object was passed to the `Perform` method then downloaded data is written to it; this object must be a `BinaryStream` otherwise `GetDownloadedData` will return an empty string.
