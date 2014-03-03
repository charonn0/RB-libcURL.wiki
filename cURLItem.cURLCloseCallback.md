# Delegate [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).cURLCloseCallback

##Method Signature
    Private Delegate Function cURLCloseCallback(UserData As Integer, cURLSocket As Integer) As Integer

##Notes
Used in [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) to set callback functions.

##Implemented by
* [cURLItem.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)