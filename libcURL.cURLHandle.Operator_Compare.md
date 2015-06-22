#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Compare

##Method Signature
```vbnet
 Function Operator_Compare(OtherHandle As cURLHandle) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherHandle|`cURLHandle`|The curl handle being compared to `Self`.|

##Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |Self and `OtherHandle` were initialized using the same `CURL_GLOBAL_*` constant.|
|`Non-zero`|Self and `OtherHandle` were initialized using different constants.|

##Notes
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `cURLHandle`. 