#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Operator_Compare

##Method Signature
```vbnet
 Function Operator_Compare(OtherForm As MultipartForm) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherForm|`MultipartForm`|The `MultipartForm` to be compared against.|

##Return value
|Value|Meaning|
|-----|-------|
|`0`  |Self and `OtherForm` refer to the same handle|
|`1` or `-1`|Self and `OtherForm` refer to different handles|

##Notes
This method [overloads the comparison operator](http://docs.xojo.com/index.php/Operator_Compare)(`=`), permitting direct comparisons between instances of `MultipartForm`. 


##See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
