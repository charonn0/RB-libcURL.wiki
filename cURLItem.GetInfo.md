#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle).GetInfo

##Method Signature
```vbnet
 Function GetInfo(InfoType As Integer) As Variant
```

##Notes
Calls [curl_easy_getinfo](http://curl.haxx.se/libcurl/c/curl_easy_getinfo.html). Returns a Variant suitable to contain the `InfoType` requested. If the `InfoType` is not among the values known by this function, a `TypeMismatchException` will be raised. This method returns various data about the most recently completed connection (successful or not.) As such, it is not useful to call this method before the first connection attempt.

##See also
* [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption)