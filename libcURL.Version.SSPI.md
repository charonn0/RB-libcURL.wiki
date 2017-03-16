# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).SSPI

## Property Declaration
```vbnet
 Dim SSPI As Boolean
```

## Remarks
If `True`, libcURL was built with support for SSPI. This is only available on Windows and makes libcurl use Windows-provided functions for Kerberos, NTLM, SPNEGO and Digest authentication. It also allows libcurl to use the current user credentials without the app having to pass them on.

## See also
* [CURL_VERSION_SSPI](https://curl.haxx.se/libcurl/c/curl_version_info.html#CURL_VERSION_SSPI) in the libcURL documentation