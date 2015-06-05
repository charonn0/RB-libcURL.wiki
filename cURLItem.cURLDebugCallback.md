#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle).cURLDebugCallback

##Method Signature
```vbnet
 Private Delegate Function cURLDebugCallback(Handle As Integer, info As curl_infotype, data As Ptr, size As Integer, UserData As Integer) As Integer
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DebugCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption)