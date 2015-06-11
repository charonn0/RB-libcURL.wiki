#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).WriteCallback

##Callback Method Signature
```vbnet 
 Private Shared Function WriteCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances), which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances) and calls [EasyHandle._curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlWrite)

##See also
* [EasyHandle.DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)