# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).HTTPCompression

## Property Declaration
```realbasic
 Dim HTTPCompression As Boolean
```

## Remarks
Gets and sets whether libcurl will request HTTP compression. Setting this to `True` will enable/request all forms of compression that libcurl was built to use (zlib, bzip2, brotli, ZStd, etc.)

## See also
* [CURLOPT_ACCEPT_ENCODING](http://curl.haxx.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html) in the libcURL documentation.
