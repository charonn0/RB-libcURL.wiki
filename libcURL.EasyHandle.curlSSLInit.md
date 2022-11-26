# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlSSLInit

## Method Signature
```realbasic
 Private Function curlSSLInit(SSLCTX As Ptr) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInitCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SSLInit](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInit) event.
