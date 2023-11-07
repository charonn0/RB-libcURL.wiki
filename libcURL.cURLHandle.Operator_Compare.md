# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).Operator_Compare

## Method Signature
```realbasic
 Protected Function Operator_Compare(OtherHandle As cURLHandle) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherHandle|`cURLHandle`|The curl handle being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |Self and `OtherHandle` were initialized using the same `CURL_GLOBAL_*` constant.|
|`Non-zero`|Self and `OtherHandle` were initialized using different constants.|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `cURLHandle`. 

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Constructor)