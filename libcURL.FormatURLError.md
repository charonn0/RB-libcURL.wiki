# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatURLError

## Method Signature
```realbasic
 Protected Function FormatURLError(cURLURLError As Integer, Encoding As TextEncoding = Nil) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLURLError|Integer|The error number to format|
|Encoding|TextEncoding|Optional. If specified, the encoding that the message should be converted into.|

## Return value
Returns a human-readable message for the `cURLURLError`.

## Remarks
Pass a libcURL URL parser error number, returns the error message for that error number. If a `TextEncoding` is specified, the message is converted into that encoding; otherwise, the message is encoded using ASCII.

## See also:
* [`URLParser`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser) 
* [`curl_url_strerror`](http://curl.haxx.se/libcurl/c/curl_url_strerror.html) in the libcURL documentation.
* [`curlucode`](https://curl.se/libcurl/c/libcurl-errors.html#CURLUcode) in the libcURL documentation.