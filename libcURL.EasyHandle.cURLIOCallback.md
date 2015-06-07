#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLIOCallback

##Method Signature
```vbnet 
Private Delegate Function cURLIOCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Used in [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

##Implemented by
* [EasyHandle.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderCallback)
* [EasyHandle.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback)
* [EasyHandle.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)

##See also
[EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)