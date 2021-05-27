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
|`SSLVersion.SSLv2`|SSL version 2.x _**Deprecated. Do Not Use**_|
|`SSLVersion.SSLv3`|SSL version 3.x _**Deprecated. Do Not Use**_|
|`SSLVersion.Max_TLSv1_0`|TLSv1.0 is the highest supported version (libcURL >=7.54.0)|
|`SSLVersion.Max_TLSv1_1`|TLSv1.1 is the highest supported version (libcURL >=7.54.0)|
|`SSLVersion.Max_TLSv1_2`|TLSv1.2 is the highest supported version (libcURL >=7.54.0)|
|`SSLVersion.Max_TLSv1_3`|TLSv1.3 is the highest supported version (libcURL >=7.54.0)|
|`SSLVersion.Max_Default`|Equivalent to `Max_TLSv1_2` (libcURL < 7.61.0) or `Max_TLSv1_3` (libcurl >= 7.61.0)|

## See also
* [CURLOPT_SSLVERSION](http://curl.haxx.se/libcurl/c/CURLOPT_SSLVERSION.html) in the libcURL documentation.