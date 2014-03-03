# Delegate [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLProgressCallback

##Method Signature
    Private Delegate Function cURLProgressCallback(UserData As Integer, dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ProgressCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)