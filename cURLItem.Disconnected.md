#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Disconnected

##Event Signature
```vbnet
 Event Sub Disconnected(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A unique value corresponding to an internal libcURL socket descriptor.|

##Notes
A socket created by libcURL has disconnected. For multi-connection protocols like FTP, this may not mean that the session has ended.

The `Socket` parameter identifies which connection has terminated. This is the same parameter that was passed to the [`CreateSocket`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CreateSocket) event.

This event will be raised one or more times during a transfer, depending on the protocol and the semantics of the request.

##See also
* [cURLItem.CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback)
* [cURLItem._curlClose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlClose)