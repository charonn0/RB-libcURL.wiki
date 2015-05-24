#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).CreateSocket

##Event Signature
```vbnet
 Event Sub CreateSocket(Socket As Integer)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A value corresponding to a libcURL socket descriptor.|

##Notes
The `Socket` parameter identifies which connection is about to be established. This is the same parameter that will be passed to the [`Disconnected`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Disconnected) event.

This event will be raised one or more times during a transfer, depending on the protocol and the semantics of the request.

##See also
* [cURLItem._curlOpen](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlOpen)
* [cURLItem.OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.OpenCallback)
* [cURLItem.cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLOpenCallback)
