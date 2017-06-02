# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Serialize

## Method Signatures
```vbnet
 Function Serialize() As String
 Function Serialize(WriteTo As Writeable) As Boolean
```

## Parameters
### `Serialize(Writeable)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|A serialized representation of the form will be written to this object. Pass `Nil` to raise the [`SerializePart`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.SerializePart) event instead.|

## Return value
### `Serialize()`
A serialized representation of the form.

### `Serialize(Writeable)`
If `True` the operation succeeded. Otherwise, check [MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for details.

## Remarks
Serializes the form structure into a multipart/form-data string. The serialized form may be used with other HTTP libraries, including the built-in HTTPSocket. Serialization can be a slow operation, so it should be done sparingly.

Serialized forms can be reconstituted by using the [Deserialize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Deserialize) method.

Form elements whose value is an instance of `EasyHandle` raise the [DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded) event of the `EasyHandle`, but only when the form is actually about to be sent to the server. As such, these elements will be _empty_ if you call `Serialize` before the form is sent to a server.

## Example
```vbnet
  Dim form As New libcURL.MultipartForm
  Call form.AddElement("username", "Bob")
  Call form.AddElement("password", "seekrit")
  Dim formdata As String = form.Serialize
```
After running, the contents of the `formdata` String will be:
```
  Content-Type: multipart/form-data; boundary=------------------------82a03fc80fa35c1c
  --------------------------82a03fc80fa35c1c
  Content-Disposition: form-data; name="username"
  
  Bob
  --------------------------82a03fc80fa35c1c
  Content-Disposition: form-data; name="password"
  
  seekrit
  --------------------------82a03fc80fa35c1c--
```
## See also
* [curl_formget](http://curl.haxx.se/libcurl/c/curl_formget.html) in the libcURL documentation.