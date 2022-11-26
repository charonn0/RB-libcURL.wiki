# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).IsSSLCertOK

## Property declaration
```realbasic
 Dim IsSSLCertOK As Boolean
```
## Return value
Returns `True` if the server's SSL/TLS certificate was both:
1. Issued by a [trusted certificate authority](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile), and;
2. Issued to the remote host that is presenting it to us.

If the connection did not use SSL/TLS then this property will always be `False`.

## Remarks
This property [requires](https://curl.haxx.se/docs/knownbugs.html#CURLINFO_SSL_VERIFYRESULT_has_li) either OpenSSL/boringssl/libressl, NSS, or GnuTLS as the SSL backend. If libcURL was built using one of the other supported SSL libraries then this property is unavailable.

## See also
* [EasyHandle.Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure)
* [CURLINFO_SSL_VERIFYRESULT](https://curl.haxx.se/libcurl/c/CURLINFO_SSL_VERIFYRESULT.html) in the libcurl documentation