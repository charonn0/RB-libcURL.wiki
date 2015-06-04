#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatError

##Method Signature
```vbnet
 Protected Function FormatError(cURLErrorNumber As Integer) As String
```

##Return value
Returns a human-readable message for the `cURLErrorNumber`.

##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLErrorNumber|Integer|The error number to format|

##Notes
Pass a libcURL error number, returns the error message for that error number.

##See also:
* [`FormatMultiError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatMultiError) 
* [`FormatShareError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.FormatShareError)
* [`curl_easy_strerror`](http://curl.haxx.se/libcurl/c/curl_easy_strerror.html) in the libcURL documentation.