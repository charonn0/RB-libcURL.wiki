# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).GetInfo

## Method Signature
```vbnet
 Function GetInfo(InfoType As Integer) As Variant
```

## Remarks
Reads various metadata about the most recent transfer. The `InfoType` parameter is one of the constants defined in the [`libcURL.Info`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info) module.

## See also
* [EasyHandle.GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo)
* [curl_easy_getinfo](http://curl.haxx.se/libcurl/c/curl_easy_getinfo.html) in the libcURL documentation