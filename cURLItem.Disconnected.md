#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Disconnected

##Event Signature
```vbnet
 Event Sub Disconnected(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|An integer value corresponding to an internal libcURL socket descriptor.|

##Notes
A socket created by libcURL has disconnected. For multi-connection protocols like FTP, this may not mean that the session has ended.

The `Socket` parameter identifies which connection has terminated. This is the same parameter which is passed to the `CreateSocket` event.

##See also
* [cURLItem.CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CreateSocket)
* [cURLItem.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback)
* [cURLItem.curlClose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlClose)