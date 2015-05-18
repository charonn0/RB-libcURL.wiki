#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).SSLInitCallback

##Callback Method Signature
```vbnet
 Private Shared Function SSLInitCallback(Handle As Integer, SSLCTXStruct As Ptr, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem.curlSSLInit](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlSSLInit)

##See also
* [cURLItem.SSLInit](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInit)
* [cURLItem.cURLSSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLSSLInitCallback)