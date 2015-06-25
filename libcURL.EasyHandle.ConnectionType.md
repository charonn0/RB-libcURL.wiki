#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ConnectionType

##Property Declaration
```vbnet
 Dim ConnectionType As Integer
```

##Notes
By default, libcURL will decide when to use SSL based on the URL. Use this property enable, disable, or force the use of SSL.

|Connection type|Comment|
|---------------|-------|
|`CURLUSESSL_NONE`|Let libcURL decide (default)|
|`CURLUSESSL_TRY`|Attempt using SSL, proceed without it if unavailable|
|`CURLUSESSL_CONTROL`|Force FTP control connections to use SSL|
|`CURLUSESSL_ALL`|Force all connections to use SSL|

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure)
* [CURLOPT_USE_SSL](http://curl.haxx.se/libcurl/c/CURLOPT_USE_SSL.html) in the libcURL documentation.