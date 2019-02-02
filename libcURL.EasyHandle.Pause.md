# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Pause

## Method Signature
```vbnet
 Function Pause(Mask As Integer = CURLPAUSE_ALL) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Mask|Integer|Optional. A bitmask of one or more `CURLPAUSE_*` constants that controls whether uploads and/or downloads are paused. If this parameter is not specified then both are paused.|

## Return value
If the operation succeeded this method returns `True`. If it returns `False` the operation failed and the curl error number is stored in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError).

## Remarks
Pauses a transfer's upload and/or download operation.

## See also
* [EasyHandle.Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Resume)
* [curl_easy_pause](http://curl.haxx.se/libcurl/c/curl_easy_pause.html) in the libcURL documentation.