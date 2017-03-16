# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).HTTPPipelining

## Property declaration
```vbnet
 Dim HTTPPipelining As Boolean
```
## Remarks
Gets and sets whether two (or more) HTTP/1.1 requests which are added to the same `MultiHandle` can be pipelined over the same connection. If the server does not support pipelining then the requests are performed normally.

## See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[HTTPMultiplexing](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HTTPMultiplexing)
* [`CURLMOPT_PIPELINING` in the libcURL documentation](https://curl.haxx.se/libcurl/c/CURLMOPT_PIPELINING.html)