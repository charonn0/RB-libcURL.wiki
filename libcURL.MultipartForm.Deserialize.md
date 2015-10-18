#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Deserialize

##Method Signatures
```vbnet
 Shared Function Deserialize(FormData As String) As libcURL.MultipartForm
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|FormData|String|A serialized multipart form.|

##Return value
The deserialzed form data as a `MultiPartForm` object.

##Remarks
Deserializes a multipart form structure into a `MultiPartForm` object. 

##See also
* [Serialize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Serialize)