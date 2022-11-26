# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlOpen

## Method Signature
```realbasic
 Private Function curlOpen(SocketType As Integer, Socket As Ptr) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.OpenCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CreateSocket) event.
