#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Progress

##Event Signature
```vbnet
 Event Function Progress(dlTotal As UInt64, dlNow As UInt64, ulTotal As UInt64, ulNow As UInt64) As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|dlTotal|UInt64|The total number of bytes libcURL expects to download in this transfer.|
|dlNow|UInt64|The number of bytes downloaded so far.|
|ulTotal|UInt64|The total number of bytes libcURL expects to upload in this transfer.|
|ulNow|UInt64|The number of bytes uploaded so far.|

##Return value
Return `True` to **abort** the transfer.

##Remarks
This event handles either the [CURLOPT_XFERINFOFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_XFERINFOFUNCTION.html) (libcURL 7.32.0 and newer) or the [CURLOPT_PROGRESSFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_PROGRESSFUNCTION.html) callbacks. The selection will be made at runtime. 

This event will be raised at a varying but frequent interval. If you don't need it then you should consider disabling progress callbacks. This can provide a modest performance boost:

```vbnet
 Dim e As New libcURL.EasyHandle
 If Not e.SetOption(libcURL.Opts.NOPROGRESS, True) Then Raise New libcURL.cURLException(e)
```

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgress)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgressCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[UseProgressEvent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent)