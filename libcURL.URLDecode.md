#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLDecode

##Method Signature
```vbnet
 Protected Function URLDecode(Data As String, Optional EasyItem As libcURL.EasyHandle) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to decode|
|EasyItem|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|Optional. An easy handle to use|

##Return value
The decoded string.

##Notes
This method provides access to the URLDecode function of libcURL; modern versions of REALbasic and Xojo provide the [DecodeURLComponent](http://docs.xojo.com/index.php/DecodeURLComponent) method which should be preferred over this method.

libcURL needs an easy_handle to decode data. If `EasyItem` is not Nil, then the EasyItem is used; otherwise a new `EasyItem` is constructed.

##See also
* [URLEncode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLEncode)