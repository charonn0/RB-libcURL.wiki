# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SSLVersion

## Property Declaration
```vbnet
 Dim SSLVersion As libcURL.SSLVersion
```

## Remarks
Gets and sets the SSL version to use.

### SSLVersion enum members

|Name|Comment|
|----|-------|
|`SSLVersion.Default`|Let libcURL decide which SSL version to use.|
|`SSLVersion.TLSv1`|TLS version 1.x|
|`SSLVersion.TLSv1_0`|TLS version 1.0 only (libcURL >=7.34.0)|
|`SSLVersion.TLSv1_1`|TLS version 1.1 only (libcURL >=7.34.0)|
|`SSLVersion.TLSv1_2`|TLS version 1.2 only (libcURL >=7.34.0)|
|`SSLVersion.TLSv1_3`|TLS version 1.3 only (libcURL >=7.52.0)|
|`SSLVersion.SSLv2`|SSL version 2.x|
|`SSLVersion.SSLv3`|SSL version 3.x|

## See also
* [CURLOPT_SSLVERSION](http://curl.haxx.se/libcurl/c/CURLOPT_SSLVERSION.html) in the libcURL documentation.