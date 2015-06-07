#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle).WriteCallback

##Callback Method Signature
```vbnet 
 Private Shared Function WriteCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Instances), which contains weak references to instances of EasyHandle. This callback locates the specific instance in [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Instances) and calls [EasyHandle.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.curlWrite)

##See also
* [EasyHandle.DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DataAvailable)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.cURLIOCallback)