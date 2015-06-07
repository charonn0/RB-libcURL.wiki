#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).Constructor

##Method Signature
```vbnet
 Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```
##Notes
Calls the [overridden superclass constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Constructor), and creates a new curl share handle.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised

