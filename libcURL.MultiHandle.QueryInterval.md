#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).QueryInterval

##Method Signature
```vbnet
 Function QueryInterval() As Double
```
##Return Value
Returns libcURL's best estimate for an optimum interval, in seconds, between calls to [`PerformOnce`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce). An interval of `1.0` means that `PerformOnce` may be called immediately. An interval that is less-than `0.0` means that libcURL has no estimate at this time.

##Remarks
`PerformOnce` must be executed one or more times with an interval between each call. This method returns libcURL's suggested interval in milliseconds.

##See also
* [`curl_multi_timeout`](http://curl.haxx.se/libcurl/c/curl_multi_timeout.html) from the libcurl documentation.