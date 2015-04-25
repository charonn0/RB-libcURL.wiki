#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).Constructor

##Method Signature
```vbnet
 Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```
##Notes
Initializes libcURL and creates a new curl multi stack.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised

