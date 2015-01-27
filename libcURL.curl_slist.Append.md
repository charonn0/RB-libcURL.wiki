#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curl_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist).Append

##Method Signature
```vbnet
 Function Append(Data As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to be appended to the list|

##Return value
Returns `True` if the operation succeeded. Check [`curl_slist`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist).[`LastError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.LastError) for the error number if this method returns `False`.

##Notes
Adds a string to the list of strings. For example, the HTTP header `Connection: close` would be added like this:
```vbnet
   Dim curllist As New libcURL.curl_slist
   curllist.Append("Connection: close")
```