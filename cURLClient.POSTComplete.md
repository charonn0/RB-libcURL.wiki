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
_Asynchronously_ `POST` the passed `FormData` via HTTP(S) using multipart/form-data encoding. 

The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements. `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.