#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)._curlOpen

##Method Signature
```vbnet
 Private Function _curlOpen(SocketType As Integer, Socket As Ptr) As Integer
```

##Notes
Do not call this method.

This method is called only by [cURLItem.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.OpenCallback). Raises the [cURLItem.CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CreateSocket) event.
