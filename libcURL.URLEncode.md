#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLEncode

##Method Signature
```vbnet
 Protected Function URLEncode(Data As String, Optional EasyItem As libcURL.EasyHandle) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to encode|
|EasyItem|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|Optional. An easy handle to use|

##Return value
The encoded string.

##Notes
This method provides access to the URLEncode function of libcURL; modern versions of REALbasic and Xojo provide the [EncodeURLComponent](http://docs.xojo.com/index.php/EncodeURLComponent) method which should be preferred over this method.

libcURL needs an easy_handle to encode data. If `EasyItem` is not Nil, then the EasyItem is used; otherwise a new `EasyItem` is constructed.

##See also
* [URLDecode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLDecode)