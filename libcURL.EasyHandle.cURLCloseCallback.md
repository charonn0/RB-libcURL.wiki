#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLCloseCallback

##Method Signature
```vbnet
 Private Delegate Function cURLCloseCallback(UserData As Integer, cURLSocket As Integer) As Integer
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)