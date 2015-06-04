#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatShareError

##Method Signature
```vbnet
 Protected Function FormatShareError(cURLShareError As Integer) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLShareError|Integer|The error number to format|

##Notes
Pass a libcURL share interface error number, returns the error message for that error number.

##See also:
* [`FormatError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatError) 
* [`FormatMultiError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatMultiError)
* [`curl_share_strerror`](http://curl.haxx.se/libcurl/c/curl_multi_strerror.html) in the libcURL documentation.