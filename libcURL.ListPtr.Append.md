#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Append

##Method Signature
```vbnet
 Function Append(Data As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to be appended to the list|

##Return value
Returns `True` if the operation succeeded. Check [`ListPtr`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).[`LastError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

##Notes
Adds a string to the list of strings. For example, the HTTP header `Connection: close` would be added like this:
```vbnet
   Dim curllist As New libcURL.ListPtr
   curllist.Append("Connection: close")
```