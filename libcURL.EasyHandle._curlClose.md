# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)._curlClose

##Method Signature
```vbnet 
 Private Sub _curlClose(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A unique value corresponding to an internal libcURL socket descriptor.|

##Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Disconnected](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Disconnected) event.
