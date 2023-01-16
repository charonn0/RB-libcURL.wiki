# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Constructor

## Method Signature
```realbasic
 Sub Constructor()
 'Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```
## Remarks
Creates a new, empty `MultiHandle`.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised.

