#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).Post

##Method Signatures
```vbnet
 Function Post(URL As String, FormData As Dictionary, WriteTo As Writeable = Nil) As Boolean
 Sub Post(URL As String, FormData As Dictionary, WriteTo As Writeable = Nil)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to which the form should be posted.|
|FormData|`Dictionary`|An HTML form.|
|WriteTo|`Writeable`|Optional. An object which implements the `Writeable` interface.|

##Return value
The synchronous version of this method returns a Boolean indicating success.

##Notes
`POST` the passed `FormData` via HTTP(S) using `multipart/form-data` encoding. The `FormData` dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.

##See also
* [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get)
* [cURLClient.Head](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put)