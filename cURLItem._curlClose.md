# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlClose

##Method Signature
```vbnet 
 Private Sub _curlClose(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A unique value corresponding to an internal libcURL socket descriptor.|

##Notes
Do not call this method.

This method is called only by [cURLItem.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback). Raises the [cURLItem.Disconnected](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Disconnected) event.
