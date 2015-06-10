#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Compare

##Method Signature
```vbnet
 Function Operator_Compare(OtherHandle As cURLHandle) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherHandle|`cURLHandle`|The curl handle to be compared against.|

##Notes
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `cURLHandle`. 