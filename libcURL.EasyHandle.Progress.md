#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Progress

##Event Signature
```vbnet
 Event Function Progress(dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|`dltotal`|`UInt64`|total number of bytes libcurl expects to download in this transfer|
|`dlnow`|`UInt64`|number of bytes downloaded so far|
|`ultotal`|`UInt64`|total number of bytes libcurl expects to upload in this transfer. 
|`ulnow`|`UInt64`|number of bytes uploaded so far|

##Return Value
Return `True` to abort the transfer.

##Remarks
This event is raised in response to libcURL invoking [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProgressCallback). 

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlProgress)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProgressCallback)
* [`CURLOPT_XFERINFOFUNCTION` in the libcURL documentation](http://curl.haxx.se/libcurl/c/CURLOPT_XFERINFOFUNCTION.html)