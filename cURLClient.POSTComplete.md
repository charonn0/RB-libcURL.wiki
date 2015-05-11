#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).POSTComplete

##Event Signature
```vbnet
 Event Sub POSTComplete(PostedForm As Dictionary, Output As Readable)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|PostedForm|Dictionary|An HTML form.|
|Output|Readable|A BinaryStream containing any downloaded data.|

##Notes
The `PostedForm` parameter is a reference to the same Dictionary which was passed to `Post`.
