# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).SetOptionPtr

## Method Signature
```realbasic 
 Function SetOptionPtr(OptionNumber As Integer, NewValue As Ptr) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|A cURL option number|
|NewValue|Ptr (see remarks)|The new value for the option|

## Return value
Returns `True` if the operation succeeded. Check [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
Calls [curl_share_setopt](http://curl.haxx.se/libcurl/c/curl_share_setopt.html). 

## See also
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
