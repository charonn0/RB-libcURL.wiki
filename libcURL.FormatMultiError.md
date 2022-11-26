# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatMultiError

## Method Signature
```realbasic
 Protected Function FormatMultiError(cURLMultiError As Integer, Encoding As TextEncoding = Nil) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLMultiError|Integer|The error number to format|
|Encoding|TextEncoding|Optional. If specified, the encoding that the message should be converted into.|

## Remarks
Pass a libcURL multi interface error number, returns the error message for that error number. If a `TextEncoding` is specified, the message is converted into that encoding; otherwise, the message is encoded using ASCII.

## See also:
* [`FormatError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError) 
* [`FormatShareError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatShareError)
* [`curl_multi_strerror`](http://curl.haxx.se/libcurl/c/curl_multi_strerror.html) in the libcURL documentation.