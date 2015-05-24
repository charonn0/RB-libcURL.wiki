#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlSeek

##Method Signature
```vbnet
 Private Function _curlSeek(Offset As Integer, Origin As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekCallback). Raises the [cURLItem.SeekStream](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekStream) event.
