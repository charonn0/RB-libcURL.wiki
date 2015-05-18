#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).ReadCallback

##Callback Method Signature
```vbnet
 Private Shared Function ReadCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem.curlRead](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlRead)

##See also
* [cURLItem.DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataNeeded)
* [cURLItem.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLIOCallback)