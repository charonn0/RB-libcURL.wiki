# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlHeader

##Method Signature
```vbnet
 Private Function _curlHeader(char As Ptr, size As Integer, nmemb As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback). Raises the [cURLItem.HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderReceived) event.
