#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SetFormData

##Method Signatures
```vbnet
 Sub SetFormData(FormData As libcURL.MultipartForm)
 Sub SetFormData(FormData() As String)
```

##Parameters
###`SetFormData(Dictionary)`
|Name|Type|Comment|
|----|----|-------|
|FormData|[`MultipartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)|An HTML form.|
###`SetFormData(String())`
|Name|Type|Comment|
|----|----|-------|
|FormData|`String` array|An HTML form.|


##Remarks
To encode the form using `multipart/form-data`, pass a `MultipartForm` object. You may also pass a `Dictionary` of `NAME`:`VALUE` pairs to be [automatically converted](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert) into a `MultipartForm`. When passing a `Dictionary`, `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.

To encode the form using `application/x-www-form-urlencoded`, pass an array of URL-encoded `NAME=VALUE` strings comprising HTML form elements. The form will be encoded as `application/x-www-form-urlencoded`.

Call [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData) to clear the form before reusing the `EasyHandle`.

##See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)