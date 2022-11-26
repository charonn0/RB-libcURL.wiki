# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLInitRequestCallback

## Method Signature
```realbasic 
 Private Delegate Function cURLInitRequestCallback(UserData As Integer, PrimaryIP As Ptr, LocalIP As Ptr, PrimaryPort As Int32, LocalPort As Int32) As Integer
```

## Remarks
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

## Implemented by
* [EasyHandle.InitRequestCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitRequestCallback)