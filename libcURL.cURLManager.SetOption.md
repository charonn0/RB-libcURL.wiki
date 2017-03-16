# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).SetOption

## Method Signature
```vbnet 
 Function SetOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|A cURL option number|
|NewValue|Variant|The new value for the option|

## Return value
If the option was set this method returns `True`. If it returns `False` the option was not set and the curl error number is stored in [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.LastError).

## Remarks
Call this method with a curl easy option number and a value that is acceptable for that option. 

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)