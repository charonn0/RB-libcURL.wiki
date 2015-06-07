# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).IsAtLeast

##Method Signature
```vbnet
 Protected Function IsAtLeast(Major As Integer, Minor As Integer, Patch As Integer) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Major|Integer|The major version number|
|Minor|Integer|The minor version number|
|Patch|Integer|The patch version number|

##Return value
Returns `True` if libcURL is available and at least the version specified, otherwise returns False.
