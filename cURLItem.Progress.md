#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Progress

##Event Signature
```vbnet
 Event Function Progress(dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|`dltotal`|`UItn64`|total number of bytes libcurl expects to download in this transfer|
|`dlnow`|`UInt64`|number of bytes downloaded so far|
|`ultotal`|`UInt64`|total number of bytes libcurl expects to upload in this transfer. 
|`ulnow`|`UInt64`|number of bytes uploaded so far|

##Return Value
Return 0 to continue the transfer, or non-zero to abort.

##Notes
This event is raised in response to libcURL invoking [cURLItem.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ProgressCallback). 

##See also
* [cURLItem._curlProgress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlProgress)
* [cURLItem.ProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ProgressCallback)
* [`CURLOPT_PROGRESSFUNCTION` in the libcURL documentation](http://curl.haxx.se/libcurl/c/curl_easy_setopt.html#CURLOPTPROGRESSFUNCTION)