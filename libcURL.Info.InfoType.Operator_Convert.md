# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).[InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType).Operator_Convert

## Method Signatures
```realbasic
 Function Operator_Convert() As Int32
 Sub Operator_Convert(InfoID As Int32)
 Sub Operator_Convert(Name As String)
```

## Parameters
### `Operator_Convert(Int32)`
|Name|Type|Comment|
|----|----|-------|
|InfoID|`Int32`|A literal infotype number.|
### `Operator_Convert(String)`
|Name|Type|Comment|
|----|----|-------|
|Name|`String`|The name or alias of an infotype.|

## Return value (when converting *to* `Int32`)
A literal infotype number.

## Remarks
These methods overload the conversion operator (`=`). Using them you can convert a number, name, or alias to a new instance of `InfoType` and back into a number again.

## Syntax example
```realbasic
Dim info As libcURL.Info.InfoType = "EFFECTIVE_METHOD"
Dim number As Int32 = info
```
