#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatMultiError

##Method Signature
```vbnet
 Protected Function FormatMultiError(cURLMultiError As Integer) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLMultiError|Integer|The error number to format|

##Notes
Pass a libcURL multi interface error number, returns the error message for that error number.

##See also:
* [`FormatError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError) 
* [`FormatShareError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatShareError)
* [`curl_multi_strerror`](http://curl.haxx.se/libcurl/c/curl_multi_strerror.html) in the libcURL documentation.