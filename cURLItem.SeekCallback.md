#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).SeekCallback

##Callback Method Signature
```vbnet 
 Private Shared Function SeekCallback(Userdata As Integer, Offset As Integer, Origin As Integer) As Integer
```

##Notes
Do not call this method.

Called by libcURL. UserData is a key into [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances), which contains weak references to instances of cURLItem. This callback locates the specific instance in [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances) and calls [cURLItem.curlSeek](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlSeek)

##See also
* [cURLItem.SeekStream](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekStream)
* [cURLItem.cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLOpenCallback)