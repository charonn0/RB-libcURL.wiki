# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).SetSSLBackend

## Method Signature
```xojo
 Protected Sub SetSSLBackend(BackEnd As libcURL.SSLBackEnd)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|BackEnd|[SSLBackEnd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.SSLBackEnd)|The SSL/TLS backend to use.|

## Remarks
Pass a member of the `SSLBackEnd` enum. This method must be called before any other libcURL method (with the exception of `EnumSSLBackEnds()`). If the requested backend is not available, if it is too late to set the backend, or if libcurl is older than version 7.56.0 then an exception will be raised.

## See also
* [libcURL.EnumSSLBackEnds](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EnumSSLBackEnds) 
* [curl_global_sslset](https://curl.haxx.se/libcurl/c/curl_global_sslset.html) in the libcURL documentation