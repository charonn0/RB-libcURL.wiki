# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLSSLInitCallback

##Method Signature
```vbnet
 Private Delegate Function cURLSSLInitCallback(Handle As Integer, SSLCTXStruct As Ptr, UserData As Integer) As Integer
```

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInitCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)