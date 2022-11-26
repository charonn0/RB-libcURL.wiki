# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).SetSSLBackend

## Method Signature
```realbasic
 Protected Sub SetSSLBackend(BackEnd As libcURL.SSLBackEnd)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|BackEnd|[SSLBackEnd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.SSLBackEnd)|The SSL/TLS backend to use.|

## Remarks
Pass a member of the `SSLBackEnd` enum. If the requested backend is not available, if it is too late to set the backend, or if libcurl is older than version 7.56.0 then an exception will be raised.

This method can only be called before libcurl is initialized; consequently you **must not** call any other libcURL methods (besides `EnumSSLBackEnds`) before using this method. This includes methods for checking the version number ([libcURL.Version.IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast) or [libcURL.Version.IsExactly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsExactly)). 

## See also
* [libcURL.EnumSSLBackEnds](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EnumSSLBackEnds) 
* [curl_global_sslset](https://curl.haxx.se/libcurl/c/curl_global_sslset.html) in the libcURL documentation