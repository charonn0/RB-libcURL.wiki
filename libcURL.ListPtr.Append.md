# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Append

## Method Signature
```realbasic
 Function Append(Data As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to be appended to the list|

## Return value
Returns `True` if the operation succeeded. This method does not update [`LastError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError).

## Remarks
Adds a string to the list of strings. For example, the HTTP header `Connection: close` would be added like this:
```realbasic
   Dim lst As New libcURL.ListPtr
   Call lst.Append("Connection: close")
```