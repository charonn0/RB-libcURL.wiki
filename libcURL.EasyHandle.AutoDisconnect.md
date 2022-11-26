# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).AutoDisconnect
## Property Declaration
```realbasic
 Dim AutoDisconnect As Boolean
```

## Remarks
If `True`, libcURL will close sockets immediately after the transfer completes. Existing sockets will _not_ be closed immediately, but neither will they be reused in subsequent transfers.

The default is `False`, which means libcURL reuse connections when possible.

## See also
* [CURLOPT_FRESH_CONNECT](http://curl.haxx.se/libcurl/c/CURLOPT_FRESH_CONNECT.html) in the libcURL documentation
* [CURLOPT_FORBID_REUSE](http://curl.haxx.se/libcurl/c/CURLOPT_FORBID_REUSE.html) in the libcURL documentation