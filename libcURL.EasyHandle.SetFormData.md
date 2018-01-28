# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SetFormData

## Method Signatures
```vbnet
 Sub SetFormData(FormData As libcURL.MultipartForm)
 Sub SetFormData(FormData() As String)
 Sub SetFormData(FormData As libcURL.MIMEMessage)
```

## Parameters
### `SetFormData(libcURL.MultipartForm)`
|Name|Type|Comment|
|----|----|-------|
|FormData|[`MultipartForm`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)|An HTTP form.|
### `SetFormData(String())`
|Name|Type|Comment|
|----|----|-------|
|FormData|`String` array|An HTTP form.|
### `SetFormData(libcURL.MIMEMessage)`
|Name|Type|Comment|
|----|----|-------|
|FormData|[`MIMEMessage`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm)|An MIME form.|


## Remarks
To encode the form using `multipart/form-data`, pass a `MultipartForm` object. You may also pass a `Dictionary` of `NAME`:`VALUE` pairs to be [automatically converted](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert) into a `MultipartForm`

To encode the form using `application/x-www-form-urlencoded`, pass an array of URL-encoded `NAME=VALUE` strings comprising HTTP form elements.

Call [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData) to clear the form before reusing the `EasyHandle`.

## See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)