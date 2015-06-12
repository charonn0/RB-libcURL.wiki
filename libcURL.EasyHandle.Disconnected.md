#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Disconnected

##Event Signature
```vbnet
 Event Sub Disconnected(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A unique value corresponding to an internal libcURL socket descriptor.|

##Notes
A socket created by libcURL has disconnected. For multi-connection protocols like FTP, this may not mean that the session has ended.

The `Socket` parameter identifies which connection has terminated. This is the same parameter that was passed to the [`CreateSocket`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CreateSocket) event.

This event will be raised one or more times during a transfer, depending on the protocol and the semantics of the request.

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlClose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlClose)
* [CURLOPT_CLOSESOCKETFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_CLOSESOCKETFUNCTION.html) in the libcURL documentation