# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Version](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version).IsExactly

## Method Signature
```realbasic
 Protected Function IsExactly(Major As Integer, Minor As Integer, Patch As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Major|Integer|The major version number|
|Minor|Integer|The minor version number|
|Patch|Integer|The patch version number|

## Return value
Returns `True` if libcURL is exactly the version specified, otherwise returns False. 

## See also
* [libcURL.Version.IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast)