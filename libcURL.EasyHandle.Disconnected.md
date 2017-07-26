# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Disconnected(Deprecated)

## Event Signature
```vbnet
 Event Sub Disconnected(Socket As Integer)
```

|Name|Type|Comment|
|----|----|-------|
|Socket|Integer|A UNIX socket descriptor or WinSock handle|

## Remarks
This event has been deprecated and will be removed in a future version.

This event handles the [CURLOPT_CLOSESOCKETFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_CLOSESOCKETFUNCTION.html) callback. 

This event means that a socket created by libcURL has disconnected; it may or may not mean that the transfer has completed. This event will be raised one or more times over the lifetime of a EasyHandle, depending on the number and semantics of requests.

The `Socket` parameter identifies which connection has terminated. This is the same value that was passed to the [`CreateSocket`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CreateSocket) event.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlClose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlClose)