# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).OpenCallback

## Method Signature
```vbnet
 Private Shared Function OpenCallback(UserData As Integer, Socket As Integer, SocketType As Integer) As Integer
```

## Remarks
Do not call this method.

Called by libcURL. `UserData` is a key into EasyHandle.Instances, which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlOpen](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlOpen)

## See also
[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)