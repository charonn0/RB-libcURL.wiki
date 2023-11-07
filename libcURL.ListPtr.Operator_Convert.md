# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Convert

## Method Signatures
```realbasic
 Sub Operator_Convert(From() As String)
 Function Operator_Convert() As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|From|String array|An ordered array of strings|

## Return value
An ordered array of strings

## Remarks
This method [overloads the conversion operator](https://documentation.xojo.com/api/math/operator_convert.html)(`=`), permitting implicit and explicit conversion to and from a string array and a `ListPtr`. 

String elements are _copied_ from the source to the destination. When converting from a string array the ListPtr will be emptied first.

## Syntax example
```realbasic
 Dim lst As libcURL.ListPtr = Array("PWD", "CWD Foo", "DELE bar.bat")
 Dim contents() As String = lst
```
## See also
* [ListPtr.Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Compare)