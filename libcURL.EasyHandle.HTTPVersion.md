# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).HTTPVersion

## Property Declaration
```realbasic
 Dim HTTPVersion As libcURL.HTTPVersion
```

## Remarks
Gets and sets the version of HTTP to be used. Pass a member of the [HTTPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPVersion) enum.

If libcURL was built without HTTP support then setting this option will raise an [exception](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with `libcURL.Errors.UNKNOWN_OPTION` (48) as the error number.

Note that HTTP/2 is not available except in very recent versions of libcurl. If HTTP/2 is not built-in then setting this property to HTTP/2 will raise an [exception](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with `libcURL.Errors.UNSUPPORTED_PROTOCOL`(1) as the error number.

## See also
* [CURLOPT_HTTP_VERSION](http://curl.haxx.se/libcurl/c/CURLOPT_HTTP_VERSION.html) in the libcURL documentation.
