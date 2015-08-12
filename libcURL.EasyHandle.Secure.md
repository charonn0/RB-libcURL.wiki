#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Secure

##Property Declaration
```vbnet
 Dim Secure As Boolean
```

##Notes
This property controls whether libcURL validates SSL certificates before establishing the connection. It does not affect whether libcURL will use SSL in the first place (use [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType) for that).

If set to `True` (the default), libcURL will verify that certificates are both valid for the remote server _and_ signed by an authority listed in [`CA_ListFile`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile); if `CA_ListFile` is not set then all SSL connections will fail.

If set to `False` then libcURL will not verify SSL certificates when establishing an SSL connection.

##See also
* [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Default_CA_File](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File)
* [CURLOPT_SSL_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html) in the libcURL documentation.
* [CURLOPT_SSL_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html) in the libcURL documentation.
