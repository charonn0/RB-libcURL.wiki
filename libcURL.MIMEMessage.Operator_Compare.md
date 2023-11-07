# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherMessage As libcURL.MIMEMessage) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherMessage|`MIMEMessage`|The `MIMEMessage` being compared to `Self`.|

## Return value
|Value|Meaning|
|-----|-------|
|`Zero`  |Self and `OtherForm` refer to the same message|
|`Non-zero`|Self and `OtherForm` refer to different messages|

## Remarks
This method [overloads the comparison operator](https://documentation.xojo.com/api/math/operator_compare.html)(`=`), permitting direct comparisons between instances of `MIMEMessage`. 


## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Compare)
