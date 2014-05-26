#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).curlOpen

##Method Signature
```vbnet
 Private Function curlOpen(SocketType As Integer, Socket As Ptr) As Ptr
```

##Notes
Do not call this method.

This method is called only by [cURLItem.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.OpenCallback). Raises the [cURLItem.CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CreateSocket) event.
