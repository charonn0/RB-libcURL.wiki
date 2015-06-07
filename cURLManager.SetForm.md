#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).SetForm

##Method Signature
```vbnet
 Sub SetForm(FormData As libcURL.MultipartForm)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|FormData|[`MultiPartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)|An HTML form.|

##Notes
The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem. The form will be encoded as `multipart/form-data.

If you pass a Dictionary, it will be [automatically converted](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert).

##See also
* [SetFormData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetFormData)