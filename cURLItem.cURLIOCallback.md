#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLIOCallback

##Method Signature
```vbnet 
Private Delegate Function cURLIOCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback)
* [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback)
* [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)