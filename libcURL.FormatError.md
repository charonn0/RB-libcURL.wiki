#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).FormatError

##Method Signature
```vbnet
 Protected Function FormatError(cURLErrorNumber As Integer) As String
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|cURLErrorNumber|Integer|The error number to format|

##Notes
Pass a libcURL error number, returns the error message for that error number.