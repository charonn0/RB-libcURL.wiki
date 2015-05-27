#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).CreateSocket

##Event Signature
```vbnet
 Event Sub CreateSocket(Socket As Integer)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A libcURL socket descriptor.|

##Notes
This event is raised when libcURL creates a new socket and is about to attempt a connection. The `Socket` parameter is the socket's OS-specific handle. This is the same parameter that will be passed to the [`Disconnected`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Disconnected) event.

This event will be raised one or more times during a transfer, depending on the protocol and the semantics of the request. For example, most transfers over FTP will require two or more sockets.

##See also
* [cURLItem._curlOpen](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlOpen)
* [cURLItem.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.OpenCallback)
* [cURLItem.cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLOpenCallback)
