# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).HTTPMultiplexing

## Property declaration
```vbnet
 Dim HTTPMultiplexing As Boolean
```
## Remarks
Get and sets whether two (or more) HTTP/2 requests which are added to the same `MultiHandle` can be multiplexed over the same connection. libcURL must have been built with HTTP/2 support to use this option.

## See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[HTTPPipelining](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HTTPPipelining)
* [`CURLMOPT_PIPELINING` in the libcURL documentation](https://curl.haxx.se/libcurl/c/CURLMOPT_PIPELINING.html)