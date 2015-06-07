#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)._curlSSLInit

##Method Signature
```vbnet
 Private Function _curlSSLInit(SSLCTX As Ptr) As Integer
```

##Notes
Do not call this method.

This method is called only by [EasyHandle.SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInitCallback). Raises the [EasyHandle.SSLInit](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInit) event.
