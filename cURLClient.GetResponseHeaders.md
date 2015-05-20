#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).GetResponseHeaders

##Method Signature
```vbnet
 Function GetResponseHeaders() As InternetHeaders
```

##Return value
An InternetHeaders object containing the headers from the most recent transfer, or `Nil` if no headers were received.
