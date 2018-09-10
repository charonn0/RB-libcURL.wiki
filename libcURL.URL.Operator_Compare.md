# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL).Operator_Compare

## Method Signature
```vbnet
 Function Operator_Compare(OtherURL As URL) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherURL|`URL`|The `URL` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |`Self` and `OtherURL` refer to the same handle|
|`Non-zero`|`Self` and `OtherURL` refer to different handles|

## Remarks
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `URL`. 

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
