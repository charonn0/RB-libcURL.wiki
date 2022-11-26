# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).FailOnServerError

## Property Declaration
```realbasic
 Dim FailOnServerError As Boolean
```

## Remarks
Gets and sets whether HTTP error codes, for example `404 Not Found`, constitute a failure condition. The libcURL error code for such a failed transfer will be `CURLE_HTTP_RETURNED_ERROR` (22). Use `libcURL.Info.RESPONSE_CODE` as the `Infotype` parameter to the [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo) method to retrieve the HTTP status code. Refer to the [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer) for extended error details.

When this is set to `True`, the [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform) method will return `False` on HTTP requests that return a status code that is `>=400`. In addition, any downloaded data (such as an HTML error page) is discarded and the connection is terminated. 

This property is `False` by default, but be aware that the `cURLClient` class initializes it to `True`.

## See also
* [CURLOPT_FAILONERROR](http://curl.haxx.se/libcurl/c/CURLOPT_FAILONERROR.html) in the libcURL documentation.
