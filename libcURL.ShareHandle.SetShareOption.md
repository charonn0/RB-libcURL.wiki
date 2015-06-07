#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).SetShareOption

##Method Signature
```vbnet
 Protected Function SetShareOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|The cURL share option number to be updated|
|NewValue|Variant|The new value for the cURL share option number|

##Return value
Returns `True` if the operation succeeded. Check [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_share_setopt](http://curl.haxx.se/libcurl/c/curl_share_setopt.html). To set options on the superclass, call the [`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.SetOption) method.

##See also
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
