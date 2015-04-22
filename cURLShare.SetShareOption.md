#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).SetShareOption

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
Returns `True` if the operation succeeded. Check [cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_share_setopt](http://curl.haxx.se/libcurl/c/curl_share_setopt.html). To set options on the superclass, call the [`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.SetOption) method.

##See also
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)
