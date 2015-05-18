#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).WriteCallback

##Callback Method Signature
```vbnet 
 Private Shared Function WriteCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances), which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlWrite)

##See also
* [cURLItem.DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataAvailable)
* [cURLItem.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLIOCallback)