# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).FailOnServerError

## Property Declaration
```vbnet
 Dim FailOnServerError As Boolean
```

## Remarks
Gets and sets whether HTTP error codes constitute a failure condition. The error code for such a failed transfer will be `CURLE_HTTP_RETURNED_ERROR` (22). Refer to the [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer) for additional details.

When this is set to `True` (the default), the [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform) method will return `False` on HTTP requests that return a status code that is `>=400`. In addition, any downloaded data is discarded and the connection is terminated. 

## See also
* [CURLOPT_FAILONERROR](http://curl.haxx.se/libcurl/c/CURLOPT_FAILONERROR.html) in the libcURL documentation.
