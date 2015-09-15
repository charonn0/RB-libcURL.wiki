#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).QueryInterval

##Method Signature
```vbnet
 Function QueryInterval() As Integer
```
##Return Value
Returns libcURL's best estimate for an optimum interval, in milliseconds, between calls to [`PerformOnce`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce). An interval of `1` means that `PerformOnce` may be called immediately. An interval of `-1` indicates an error; check [`LastError`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for details.


##Remarks
`PerformOnce` must be executed one or more times with an interval between each call. This method returns libcURL's suggested interval in milliseconds.

See also:
* [`curl_multi_timeout`](http://curl.haxx.se/libcurl/c/curl_multi_timeout.html) from the libcurl documentation.