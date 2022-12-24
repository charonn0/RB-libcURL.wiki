# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataNeeded

## Event Signature
```realbasic
 Event Function DataNeeded(Buffer As MemoryBlock, MaxLength As Integer) As Integer
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|A buffer into which uploaded data should be copied.|
|MaxLength|Integer|The **maximum** number of bytes requested.|

## Return value
The number of bytes **actually** copied, or `0` to indicate the end of the stream. You may also return `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE` to abort or pause the transfer, respectively. If you abort or pause the transfer then any data copied to the buffer will be ignored.

## Remarks
This event handles the [CURLOPT_READFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_READFUNCTION.html) callback if no [UploadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream) is specified. It is raised by [EasyHandle.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback). This event means that the upload stream requires additional data.

Fill the `Buffer` with _no more_ than `MaxLength` bytes of data, and return the _actual_ number of bytes provided.

## See also
* [EasyHandle.UploadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream)
* [EasyHandle.curlRead](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlRead)
* [EasyHandle.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)