# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).TimeOut

## Property Declaration
```realbasic
 Dim TimeOut As Integer
```

## Remarks
The timeout in seconds for the entire transfer, including time spent establishing the connection. libcURL will abort the if the transfer has not completed before time expires. If a transfer is aborted due to the timeout elapsing [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) will be `libcURL.Errors.TIMEOUT` (28). A timeout of zero means no timeout (wait forever) and is the default.


## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ConnectionTimeOut](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionTimeOut)
* [CURLOPT_TIMEOUT](http://curl.haxx.se/libcurl/c/CURLOPT_TIMEOUT.html) in the libcURL documentation.