# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CreateSocket(Deprecated)

## Event Signature
```vbnet
 Event Sub CreateSocket(Socket As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A UNIX socket descriptor or WinSock handle|

## Remarks
This event has been deprecated and will be removed in a future version.

This event handles the [CURLOPT_SOCKOPTFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_SOCKOPTFUNCTION.html) callback. 

This event is raised when libcURL creates a new socket and is about to attempt a connection. The `Socket` parameter is the socket's OS-specific handle. This is the same parameter that will be passed to the [`Disconnected`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Disconnected) event.

This event will be raised one or more times during a transfer, depending on the protocol and the semantics of the request. For example, most transfers over FTP will require two or more sockets.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlOpen](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlOpen)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[OpenCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.OpenCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLOpenCallback)
