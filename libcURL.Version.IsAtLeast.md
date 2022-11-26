# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).IsAtLeast

## Method Signature
```realbasic
 Protected Function IsAtLeast(Major As Integer, Minor As Integer, Patch As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Major|Integer|The major version number|
|Minor|Integer|The minor version number|
|Patch|Integer|The patch version number|

## Return value
Returns `True` if libcURL is available and is at least the version specified, otherwise returns False. For example, to check for version 7.40.1:
```realbasic
 If Not libcURL.Version.IsAtLeast(7, 40, 1) Then
   MsgBox("Minimum version not available.")
 End If
```
## See also
* [libcURL.Version.IsExactly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsExactly)
