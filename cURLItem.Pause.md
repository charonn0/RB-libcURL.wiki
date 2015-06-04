#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Pause

##Method Signature
```vbnet
 Function Pause(Mask As Integer = CURLPAUSE_ALL) As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Mask|Integer|Optional. The pause mask to pass to libcURL.|

##Notes
Pass `CURLPAUSE_*` constant indicating whether to pause uploads and/or downloads.

If no error, returns _True_.

##See also
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Resume)
* [curl_easy_pause](http://curl.haxx.se/libcurl/c/curl_easy_pause.html) in the libcURL documentation.