#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataNeeded

##Event Signature
```vbnet
 Event Function DataNeeded(Buffer As MemoryBlock) As Integer
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|A fixed-size buffer into which uploaded data should be copied.|

##Return value
The number of bytes **actually** copied, or `0` to indicate the end of the stream. You may also return `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE` to abort or pause the transfer, respectively.

##Notes
This event handles the [CURLOPT_READFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_READFUNCTION.html) callback. It is raised by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback). This event means that the upload stream requires additional data.

Fill the passed `MemoryBlock` with the next chunk of data. The `Size` of the `MemoryBlock` indicates the **maximum** amount of data requested.  

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlRead](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlRead)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLCallback)