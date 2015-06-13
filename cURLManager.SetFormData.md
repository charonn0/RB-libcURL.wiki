#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).SetFormData

##Method Signatures
```vbnet
 Sub SetFormData(FormData As Dictionary)
 Sub SetFormData(FormData() As String)
```

##Parameters
###`SetFormData(Dictionary)`
|Name|Type|Comment|
|----|----|-------|
|FormData|[`Dictionary`](http://docs.xojo.com/index.php/Dictionary)|An HTML form.|
###`SetFormData(String())`
|Name|Type|Comment|
|----|----|-------|
|FormData|`String` array|An HTML form.|


##Notes
To encode the form using `multipart/form-data`, pass a Dictionary of `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.

To encode the form using `application/x-www-form-urlencoded`, pass an array of URL-encoded `NAME=VALUE` strings comprising HTML form elements.
The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` is a string containing the form-element value. The form will be encoded as `application/x-www-form-urlencoded`.

Call [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).[ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.ClearFormData) to clear the form before reusing the `cURLManager`.

##See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)