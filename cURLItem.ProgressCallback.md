#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).ProgressCallback

##Callback Method Signature
```vbnet
 Private Shared Function ProgressCallback(UserData As Integer, dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer
```

##Notes
This method uses the `StdCall` calling convention.

Called by libcURL. UserData is a key into cURLItem.Instances, which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem._curlProgress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlProgress)

##See also
* [cURLItem.Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Progress)