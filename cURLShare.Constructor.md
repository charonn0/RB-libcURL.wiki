#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).Constructor

##Method Signature
```vbnet
 Sub Constructor()
```
##Notes
Calls the [overridden superclass constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Constructor), and creates a new curl share handle.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised

