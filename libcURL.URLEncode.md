#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLEncode

##Method Signature
```vbnet
 Protected Function URLEncode(Data As String) As String
```

##Notes
Returns the URL-decoded Data. This method provides access to the URLDecode function of libcURL; modern versions of REALbasic and Xojo provide the [EncodeURLComponent](http://docs.xojo.com/index.php/EncodeURLComponent) method which should be preferred over this method.