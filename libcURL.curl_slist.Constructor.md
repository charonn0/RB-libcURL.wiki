#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curl_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist).Constructor

##Method Signature
```vbnet
 Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```

##Notes
Initializes libcURL in preparation for handling lists. 

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised
