#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Operator_Compare

##Method Signature
```vbnet
 Function Operator_Compare(OtherMulti As MultiHandle) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherMulti|`MultiHandle`|The `MultiHandle` to be compared against.|

##Return value
|Value|Meaning|
|-----|-------|
|`0`  |Self and `OtherMulti` refer to the same `multi_handle`|
|`<>0`|Self and `OtherMulti` refer to different `multi_handles`.|

##Notes
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `MultiHandle`. 


##See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
