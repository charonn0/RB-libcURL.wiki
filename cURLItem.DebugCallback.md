# Callback Method [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DebugCallback

##Method Signature
    Private Shared Function DebugCallback(Handle As Integer, info As curl_infotype, data As Ptr, size As Integer, UserData As Integer) As Integer

##Notes
Called by libcURL. UserData is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem.curlDebug](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlDebug)

##See also
* [cURLItem.Disconntected](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugMessage)