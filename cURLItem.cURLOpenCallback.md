#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLOpenCallback

##Method Signature
```vbnet
 Private Delegate Function cURLOpenCallback(UserData As Integer, SocketType As Integer, Socket As Ptr) As Ptr
```

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.OpenCallback)
* [cURLItem.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)