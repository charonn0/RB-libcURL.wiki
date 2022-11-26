# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).curlSeek

## Method Signature
```realbasic
 Private Function curlSeek(Offset As Integer, Origin As Integer) As Integer
```

## Remarks
Do not call this method.

This method is called only by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekCallback). Raises the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SeekStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekStream) event.
