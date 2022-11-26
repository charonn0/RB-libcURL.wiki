# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SSLInitCallback

## Callback Method Signature
```realbasic
 Private Shared Function SSLInitCallback(Handle As Integer, SSLCTXStruct As Ptr, UserData As Integer) As Integer
```

## Remarks
Do not call this method.

Called by libcURL. UserData is a key into EasyHandle.Instances, which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlSSLInit](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlSSLInit)

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SSLInit](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLInit)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLSSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLSSLInitCallback)