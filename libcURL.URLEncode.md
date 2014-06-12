#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLEncode

##Method Signature
```vbnet
 Protected Function URLEncode(Data As String) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to encode|

##Return value
Returns the encoded string.

##Notes
This method provides access to the URLEncode function of libcURL; modern versions of REALbasic and Xojo provide the [EncodeURLComponent](http://docs.xojo.com/index.php/EncodeURLComponent) method which should be preferred over this method.