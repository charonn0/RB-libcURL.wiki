#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Resume
##Method Signature
```vbnet
 Function Resume(Mask As Integer = CURLPAUSE_CONT) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Mask|Integer|Optional. A `CURLPAUSE_*` constant that controls whether uploads and/or downloads are resumed.|

##Notes
Resumes a transfer which was paused either by using the Pause method, or by returning `CURL_READFUNC_PAUSE` from [`DataNeeded`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded) or `CURL_WRITEFUNC_PAUSE` from [`DataAvailable`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable).

If no error, returns _True_.

##See also
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Pause)
* [curl_easy_pause](http://curl.haxx.se/libcurl/c/curl_easy_pause.html) in the libcURL documentation.