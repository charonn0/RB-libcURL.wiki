#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle).HeaderCallback

##Callback Method Signature
```vbnet
 Private Shared Function HeaderCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Instances), which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Instances) and calls [EasyHandle._curlHeader](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlHeader)

##See also
* [EasyHandle.HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.HeaderReceived)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.cURLIOCallback)