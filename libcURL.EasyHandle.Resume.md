# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Resume
## Method Signature
```realbasic
 Function Resume(Mask As Integer = CURLPAUSE_CONT) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Mask|Integer|Optional. A bitmask of one or more `CURLPAUSE_*` constants that controls whether uploads and/or downloads are resumed. If this parameter is not specified then both are resumed.|

## Return value
If the operation succeeded this method returns `True`. If it returns `False` the operation failed and the curl error number is stored in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError).

## Remarks
Resumes a transfer which was paused either by using the [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Pause) method, or by returning `CURL_READFUNC_PAUSE` from [`DataNeeded`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded) or `CURL_WRITEFUNC_PAUSE` from [`DataAvailable`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable).

## See also
* [curl_easy_pause](http://curl.haxx.se/libcurl/c/curl_easy_pause.html) in the libcURL documentation.