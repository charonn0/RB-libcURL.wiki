# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ConnectionTimeout

## Property Declaration
```realbasic
 Dim ConnectionTimeout As Integer
```

## Remarks
The connection timeout in seconds. libcURL will abort the attempt if no connection is established before time expires. If a connection is aborted due to the timeout elapsing [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) will be `libcURL.Errors.TIMEOUT` (28). The default is 300 seconds.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[TimeOut](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.TimeOut)
* [CURLOPT_CONNECTTIMEOUT](http://curl.haxx.se/libcurl/c/CURLOPT_CONNECTTIMEOUT.html) in the libcURL documentation.
