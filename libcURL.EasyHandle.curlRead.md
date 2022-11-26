# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlRead

## Method Signature
```realbasic
 Private Function curlRead(char As Ptr, size As Integer, nmemb As Integer) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded) event.
