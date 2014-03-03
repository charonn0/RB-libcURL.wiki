# Function [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).curlSSLInit

##Method Signature
    Private Function curlSSLInit(SSLCTX As Ptr) As Integer

##Notes
Do not call this method.

This method is called only by [cURLItem.SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInitCallback). Raises the [cURLItem.SSLInit](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInit) event.
