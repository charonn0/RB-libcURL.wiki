# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)._curlHeader

##Method Signature
```vbnet
 Private Function _curlHeader(char As Ptr, size As Integer, nmemb As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [EasyHandle.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderCallback). Raises the [EasyHandle.HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderReceived) event.
