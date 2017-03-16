# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Progress

## Event Signature
```vbnet
 Event Function Progress(dlTotal As Int64, dlNow As Int64, ulTotal As Int64, ulNow As Int64) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|dlTotal|Int64|The total number of bytes libcURL expects to download in this transfer.|
|dlNow|Int64|The number of bytes downloaded so far.|
|ulTotal|Int64|The total number of bytes libcURL expects to upload in this transfer.|
|ulNow|Int64|The number of bytes uploaded so far.|

## Return value
Return `True` to **abort** the transfer.

## Remarks
This event handles either the [CURLOPT_XFERINFOFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_XFERINFOFUNCTION.html) (libcURL 7.32.0 and newer) or the [CURLOPT_PROGRESSFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_PROGRESSFUNCTION.html) callbacks. The selection will be made at runtime. 

This event will be raised at a varying but frequent interval. If you don't need it then you should consider disabling progress callbacks by setting the [UseProgressEvent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent) property to `False`. This can provide a modest performance boost.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgress)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgressCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[UseProgressEvent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent)