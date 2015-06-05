#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle).cURLProgressCallback

##Method Signature
```vbnet
 Private Delegate Function cURLProgressCallback(UserData As Integer, dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.ProgressCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption)