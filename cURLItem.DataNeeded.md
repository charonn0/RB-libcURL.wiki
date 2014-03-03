#Event [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataNeeded

##Event Signature
    Event Function DataNeeded(MaximumLen As Integer) As String

##Notes
This event is raised in response to libcURL invoking [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback). _MaximumLen_ is the maximum length of the buffer which may be returned.

##See also
* [cURLItem.curlRead](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlRead)
* [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback)
* [cURLItem.cURLReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLReadCallback)