# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlDebug

## Method Signature
```realbasic
 Private Function curlDebug(info As curl_infotype, data As Ptr, Size As Integer) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugMessage) event.
