# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherMulti As MultiHandle) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherMulti|`MultiHandle`|The `MultiHandle` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`|`Self` and `OtherMulti` refer to the same handle|
|`Non-zero`|`Self` and `OtherMulti` refer to different handles|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `MultiHandle`. 


## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
