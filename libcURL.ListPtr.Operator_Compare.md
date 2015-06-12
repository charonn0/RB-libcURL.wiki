#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Compare

##Method Signature
```vbnet
 Function Operator_Compare(OtherList As ListPtr) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherList|`ListPtr`|The `ListPtr` to be compared against.|

##Return value
|Value|Meaning|
|-----|-------|
|`0`|Self and `OtherList` refer to the same handle|
|Anything but `0`|Self and `OtherList` refer to different handles|

##Notes
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `ListPtr`. 

##See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
* [ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).[Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Convert)
