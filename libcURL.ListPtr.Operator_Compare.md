# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherList As ListPtr) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherList|`ListPtr`|The `ListPtr` that is being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`zero`|`Self` and `OtherList` refer to the same list|
|`non-zero`|`Self` and `OtherList` refer to different lists|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `ListPtr`. 

Empty lists are equal to one another, but not equal to Nil.

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
* [ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).[Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Convert)
