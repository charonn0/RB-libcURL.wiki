# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Deserialize

## Method Signatures
```realbasic
 Shared Function Deserialize(FormData As String) As libcURL.MultipartForm
 Shared Function Deserialize(FormData As Readable) As libcURL.MultipartForm
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|FormData|String or a `Readable` stream|A serialized multipart form.|

## Return value
The deserialized form data as a `MultiPartForm` object.

## Remarks
Reconstitutes a [serialized](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Serialize) form.