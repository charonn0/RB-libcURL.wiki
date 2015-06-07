#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle)._curlSeek

##Method Signature
```vbnet
 Private Function _curlSeek(Offset As Integer, Origin As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [EasyHandle.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SeekCallback). Raises the [EasyHandle.SeekStream](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SeekStream) event.
