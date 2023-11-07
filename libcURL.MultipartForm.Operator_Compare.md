# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherForm As MultipartForm) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherForm|`MultipartForm`|The `MultipartForm` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |Self and `OtherForm` refer to the same handle|
|`Non-zero`|Self and `OtherForm` refer to different handles|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `MultipartForm`. 


## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
