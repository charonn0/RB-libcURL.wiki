#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLDecode

##Method Signature
```vbnet
 Protected Function URLDecode(Data As String) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to decode|

##Return value
The decoded string.

##Notes
This method provides access to the URLDecode function of libcURL; modern versions of REALbasic and Xojo provide the [DecodeURLComponent](http://docs.xojo.com/index.php/DecodeURLComponent) method which should be preferred over this method.