# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherEasy As EasyHandle) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherEasy|`EasyHandle`|The `EasyHandle` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |`Self` and `OtherEasy` refer to the same handle|
|`Non-zero`|`Self` and `OtherEasy` refer to different handles|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `EasyHandle`. 

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
