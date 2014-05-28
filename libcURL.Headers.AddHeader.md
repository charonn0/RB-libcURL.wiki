#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Headers](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers).AddHeader

##Method Signature
```vbnet
 Function AddHeader(Name As String, Value As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the header.|
|Value|String|The value of the header|

##Return value
Returns `True` if the operation succeeded. Check `Headers.LastError` for the error number if this method returns `False`.

##Notes
Adds a single header line to the list of header lines. For example, the HTTP header `Connection: close` would be added like this:
```vbnet
   Dim curlHead As New libcURL.Headers
   curlHead.AddHeader("Connection", "close")
```

##See also
* [`curl_slist_append` function in libcURL documentation](http://curl.haxx.se/libcurl/c/curl_slist_append.html)