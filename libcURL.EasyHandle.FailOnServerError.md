# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).FailOnServerError

## Property Declaration
```realbasic
 Dim FailOnServerError As Boolean
```

## Remarks
When this property is set to `True`, transfers will be aborted if the server responds with a status code that is `>=400` (for example, `404 Not Found`). Any downloaded data (such as an HTML error page) is discarded and the connection is terminated.

The libcURL error code for such a failed transfer will be `CURLE_HTTP_RETURNED_ERROR` (22). You may retrieve the HTTP status code by passing `libcURL.Info.RESPONSE_CODE` as the `Infotype` parameter to the [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo) method. For extended error details refer to the [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer) property.  

This property is `False` by default.

## See also
* [CURLOPT_FAILONERROR](http://curl.haxx.se/libcurl/c/CURLOPT_FAILONERROR.html) in the libcURL documentation.
