# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherShare As ShareHandle) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherShare|`ShareHandle`|The `ShareHandle` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |`Self` and `OtherShare` refer to the same handle|
|`Non-zero`|`Self` and `OtherShare` refer to different handles|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `ShareHandle`. 

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
