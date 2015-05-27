#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).OpenCallback

##Method Signature
```vbnet
 Private Shared Function OpenCallback(UserData As Integer, Socket As Integer, SocketType As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. `UserData` is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem._curlOpen](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlOpen)

##See also
[cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)