#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curlException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curlException).Constructor

##Method Signature
```vbnet
 Sub Constructor(Err As Integer, MultiError As Boolean = False)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Err|Integer|A cURL error number|
|MultiError|Boolean|If `True`, `Err` is a curl multi error|

##Notes
Constructs a cURLException for the `Err` number.
