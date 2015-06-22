#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Secure

##Property Declaration
```vbnet
 Dim Secure As Boolean
```

##Notes
If set to `True`, libcURL will validate all SSL certificates using the [`CA_ListFile`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile). If `CA_ListFile` is not set and `Secure=True` then all SSL connections will fail.

This property does not control whether libcURL uses SSL, merely how SSL certificates are handled if encountered. 

##See also
* [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Default_CA_File](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType)
* [CURLOPT_SSL_VERIFYPEER](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYPEER.html) in the libcURL documentation.
* [CURLOPT_SSL_VERIFYHOST](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html) in the libcURL documentation.
