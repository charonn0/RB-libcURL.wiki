#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataNeeded

##Event Signature
```vbnet
 Event Function DataNeeded(MaximumLen As Integer) As String
```

##Notes
This event is raised in response to libcURL invoking [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback). This event means that the upload buffer requires additional data. Return a string **not longer** than _MaximumLen_ bytes which will be passed to libcURL to be written to the socket.

##See also
* [cURLItem.curlRead](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlRead)
* [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback)
* [cURLItem.cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCallback)