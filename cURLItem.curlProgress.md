#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlProgress

##Method Signature
```vbnet
 Private Function _curlProgress(dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ProgressCallback). Raises the [cURLItem.Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Progress) event.
