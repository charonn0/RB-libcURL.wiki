# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).[InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType).StringValue

## Method Signature
```realbasic
 Function StringValue(Session As libcURL.EasyHandle) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Session|[`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` that you want to get info from.|

## Return value
A string representation, if one is available, of the current value of the infotype for the specified `EasyHandle`. 

## Remarks
This method is useful for displaying values to the user. If no string representation can be provided, for example if the option hasn't been set, then an empty string is returned.