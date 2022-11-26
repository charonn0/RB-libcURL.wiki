# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatError

## Method Signature
```realbasic
 Protected Function FormatError(cURLErrorNumber As Integer, Encoding As TextEncoding = Nil) As String
```

## Return value
Returns a human-readable message for the `cURLErrorNumber`.

## Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLErrorNumber|Integer|The error number to format|
|Encoding|TextEncoding|Optional. If specified, the encoding that the message should be converted into.|

## Remarks
Pass a libcURL error number, returns the error message for that error number. If a `TextEncoding` is specified, the message is converted into that encoding; otherwise, the message is encoded using ASCII.

## See also:
* [`FormatMultiError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatMultiError) 
* [`FormatShareError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatShareError)
* [`curl_easy_strerror`](http://curl.haxx.se/libcurl/c/curl_easy_strerror.html) in the libcURL documentation.