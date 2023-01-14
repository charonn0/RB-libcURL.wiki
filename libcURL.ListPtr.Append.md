# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Append

## Method Signature
```realbasic
 Sub Append(Data As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|String|The string to be appended to the list|

## Remarks
Adds a string to the list of strings. For example, the HTTP header `Connection: close` would be added like this:
```realbasic
   Dim lst As New libcURL.ListPtr
   lst.Append("Connection: close")
```