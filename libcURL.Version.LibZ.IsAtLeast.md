# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).[LibZ](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.LibZ).IsAtLeast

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
Returns `True` if LibZ is available and at least the version specified, otherwise returns False. For example, to check for version 1.2.8:
```realbasic
 If Not libcURL.Version.LibZ.IsAtLeast(1, 2, 8) Then MsgBox("Minimum version not available.")
```
