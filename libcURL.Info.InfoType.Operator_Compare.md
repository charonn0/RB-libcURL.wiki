# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).[InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherInfo As libcURL.Info.InfoType) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherInfo|`InfoType`|The infotype to compare to `Self`.|

## Return value
Returns `0` if the infotypes are the same, otherwise non-zero.

## Remarks
Since the `InfoType` class [automatically converts from an `Int32`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Operator_Convert), you can compare an instance of `InfoType` to a literal number using this method.