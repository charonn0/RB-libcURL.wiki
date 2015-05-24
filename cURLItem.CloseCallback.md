#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).CloseCallback

##Callback Method Signature
```vbnet
 Private Shared Function CloseCallback(UserData As Integer, Socket As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem._curlClose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlClose)

##See also
* [cURLItem.Disconnected](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Disconnected)
* [cURLItem.cURLCloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCloseCallback)