# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).Constructor

## Method Signature
```realbasic
 Sub Constructor()
 'Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```
## Remarks
Creates a new curl share handle.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised

