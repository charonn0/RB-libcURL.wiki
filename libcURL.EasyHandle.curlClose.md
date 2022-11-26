# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlClose

## Method Signature
```realbasic 
 Private Sub curlClose(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A UNIX socket descriptor or WinSock handle|

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Disconnected](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Disconnected) event.
