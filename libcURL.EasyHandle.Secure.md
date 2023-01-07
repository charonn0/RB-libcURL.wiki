# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Secure

## Property Declaration
```realbasic
 Dim Secure As Boolean
```

## Remarks
This property controls whether libcURL validates SSL/TLS certificates before establishing a connection. It does **not** affect whether SSL/TLS will be used in the first place (use [ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType) for that).

If set to `True` (the default), libcURL will verify that certificates are both valid for the remote server _and_ signed by an authority listed in [`CA_List`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_List) or [`CA_ListFile`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile); if neither `CA_List` nor `CA_ListFile` are set then all SSL/TLS connections will fail. 

If the remote hostname does not match the hostname on the certificate, then the error code for the transfer will be `CURLE_PEER_FAILED_VERIFICATION`(51). If the certificate is not signed by a trusted certificate authority then the error code will be `CURLE_SSL_CACERT` (60).

If set to `False` then libcURL will not verify SSL certificates when establishing an SSL connection.

## See also
* [CURLOPT_SSL_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html) in the libcURL documentation.
* [CURLOPT_SSL_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html) in the libcURL documentation.
