# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLSSLInitCallback

##Method Signature
```vbnet
 Private Delegate Function cURLSSLInitCallback(Handle As Integer, SSLCTXStruct As Ptr, UserData As Integer) As Integer
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInitCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)