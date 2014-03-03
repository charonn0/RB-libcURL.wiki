# Delegate [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLDebugCallback

##Method Signature
    Private Delegate Function cURLDebugCallback(Handle As Integer, info As curl_infotype, data As Ptr, size As Integer, UserData As Integer) As Integer

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)