#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLOpenCallback

##Method Signature
```vbnet
 Private Delegate Function cURLOpenCallback(UserData As Integer, SocketType As Integer, Socket As Ptr) As Ptr
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.OpenCallback)
* [EasyHandle.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)