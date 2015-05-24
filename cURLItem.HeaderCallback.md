#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).HeaderCallback

##Callback Method Signature
```vbnet
 Private Shared Function HeaderCallback(char As Ptr, size As Integer, nmemb As Integer, UserData As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances), which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem._curlHeader](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlHeader)

##See also
* [cURLItem.HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderReceived)
* [cURLItem.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLIOCallback)