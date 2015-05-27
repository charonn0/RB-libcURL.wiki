#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).SetOption

##Method Signature
```vbnet
 Function SetOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|The cURL option number to be updated|
|NewValue|Variant|The new value for the cURL option number|

##Return value
Returns `True` if the operation succeeded. Check [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_multi_setopt](http://curl.haxx.se/libcurl/c/curl_multi_setopt.html). 

`SetOption` accepts a Variant as the option value, but only Booleans, Integers, Ptrs, Strings and MemoryBlocks should be used. 

Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Setting an option that does not allow `NULL` to `Nil` will raise a **NilObjectException**.

##See also
* [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform)
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
* [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)