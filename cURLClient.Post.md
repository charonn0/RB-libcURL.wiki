#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Post

##Method Signature
```vbnet
 Sub Post(URL As String, FormData As Dictionary)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|FormData|`Dictionary`|An HTML form.|

##Notes
_Asynchronously_ `POST` the passed `FormData` via HTTP(S) using multipart/form-data encoding. The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements. `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.