#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Post

##Method Signatures
```vbnet
 Function Post(URL As String, FormData As libcURL.MultiPartForm = Nil, WriteTo As Writeable = Nil) As Boolean
 Sub Post(URL As String, FormData As libcURL.MultiPartForm = Nil, WriteTo As Writeable = Nil)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to which the form should be posted.|
|FormData|[`MultiPartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)|Optional. An HTML form.|
|WriteTo|`Writeable`|Optional. An object which implements the `Writeable` interface.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
`POST` the passed `FormData` (if provided) via HTTP(S) using `multipart/form-data` encoding. The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem. If you pass a Dictionary, it will be [automatically converted](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert).

##See also
* [cURLClient.SetForm](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetForm)
* [cURLClient.SetFormData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetFormData)
* [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get)
* [cURLClient.Head](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put)