#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Form](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form).Constructor

##Method Signature
```vbnet
 Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```

##Notes
Initializes libcURL and prepares the object for use.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised

##See also
* [`Form.Destructor`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Destructor)