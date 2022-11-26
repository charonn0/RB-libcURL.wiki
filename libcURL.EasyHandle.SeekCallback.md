# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SeekCallback

## Callback Method Signature
```realbasic 
 Private Shared Function SeekCallback(Userdata As Integer, Offset As Integer, Origin As Integer) As Integer
```

## Remarks
Do not call this method.

Called by libcURL. UserData is a key into [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances), which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlSeek](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlSeek)

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SeekStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekStream)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLSeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLSeekCallback)