#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).FailOnServerError

##Property Declaration
```vbnet
 Dim FailOnServerError As Boolean
```

##Remarks
Gets and sets whether HTTP error codes constitute a failure condition. If set to `True` then HTTP status codes that are greater than 400 will be considered transfer failures even if data was successfully transferred (e.g. a 404 page). The error code for such a failed transfer will be `CURLE_HTTP_RETURNED_ERROR` (22). Refer to the [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer) for additional details..


##See also
* [CURLOPT_FAILONERROR](http://curl.haxx.se/libcurl/c/CURLOPT_FAILONERROR.html) in the libcURL documentation.
