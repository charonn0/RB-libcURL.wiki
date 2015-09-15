#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ProgressCallback

##Callback Method Signature
```vbnet
 Private Shared Function ProgressCallback(UserData As Integer, dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer
```

##Remarks
This method uses the `StdCall` calling convention.

Called by libcURL. UserData is a key into EasyHandle.Instances, which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlProgress)

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Progress)