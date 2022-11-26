# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Progress

## Event Signature
```realbasic
 Event Function Progress(dlTotal As Int64, dlNow As Int64, ulTotal As Int64, ulNow As Int64) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|`dltotal`|`Int64`|total number of bytes libcurl expects to download in this transfer|
|`dlnow`|`Int64`|number of bytes downloaded so far|
|`ultotal`|`Int64`|total number of bytes libcurl expects to upload in this transfer. 
|`ulnow`|`Int64`|number of bytes uploaded so far|

## Return Value
Return `True` to abort the transfer.

## Remarks
This event is raised in response to libcURL invoking [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProgressCallback). 

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgress)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProgressCallback)
* [`CURLOPT_XFERINFOFUNCTION` in the libcURL documentation](http://curl.haxx.se/libcurl/c/CURLOPT_XFERINFOFUNCTION.html)
* [`CURLOPT_PROGRESSFUNCTION` in the libcURL documentation](http://curl.haxx.se/libcurl/c/CURLOPT_PROGRESSFUNCTION.html) (older versions)