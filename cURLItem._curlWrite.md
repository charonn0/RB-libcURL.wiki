#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlWrite

##Method Signature
```vbnet
 Private Function _curlWrite(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback). Raises the [cURLItem.DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataAvailable) event.
