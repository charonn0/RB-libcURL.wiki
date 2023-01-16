# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).SetOption

## Method Signature
```realbasic
 Function SetOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|The cURL_multi option number to be updated|
|NewValue|Variant|The new value for the option number|

## Return value
Returns `True` if the operation succeeded. Check [MultiHandle.LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
Calls [curl_multi_setopt](http://curl.haxx.se/libcurl/c/curl_multi_setopt.html). 

This method accepts a Variant as the `NewValue`, but only Booleans, Integers, Ptrs, Strings and MemoryBlocks should be used. 

Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Setting an option that does not allow `NULL` to `Nil` will raise a **NilObjectException**.

## See also
* [MultiHandle.Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
* [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)