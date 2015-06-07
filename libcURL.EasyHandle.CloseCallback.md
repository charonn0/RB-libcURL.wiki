#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CloseCallback

##Callback Method Signature
```vbnet
 Private Shared Function CloseCallback(UserData As Integer, Socket As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into EasyHandle.Instances, which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle._curlClose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlClose)

##See also
* [EasyHandle.Disconnected](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Disconnected)
* [EasyHandle.cURLCloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLCloseCallback)