# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlDebug

##Method Signature
```vbnet
 Private Function _curlDebug(info As curl_infotype, data As Ptr, Size As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugCallback). Raises the [cURLItem.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugMessage) event.
