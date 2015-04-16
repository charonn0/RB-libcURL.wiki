#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curlException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curlException).Constructor

##Method Signature
```vbnet
 Sub Constructor(ErrantItem As ErrorHandler)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Err|Integer|A cURL error number|
|ErrantItem|ErrorHandler|An object that implements the ErrorHandler interface|

##Notes
Constructs a cURLException for the `ErrantItem`. The `ErrorHandler` class interface is a private interface of the libcURL module. As such, a cURLException cannot originate outside the module.
