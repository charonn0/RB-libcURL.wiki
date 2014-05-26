#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLDecode

##Method Signature
```vbnet
 Protected Function URLDecode(Data As String) As String
```

##Notes
Returns the URL encoded Data. This method provides access to the URLEncode function of libcURL; modern versions of REALbasic and Xojo provide the [DecodeURLComponent](http://docs.xojo.com/index.php/DecodeURLComponent) method which should be preferred over this method.