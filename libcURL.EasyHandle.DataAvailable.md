# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataAvailable

## Event Signature
```realbasic
 Event Function DataAvailable(NewData As MemoryBlock) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|MemoryBlock|The data that is available.|

## Return value
The number of bytes successfully consumed which should be equal to the number of bytes provided. You may also return `CURL_WRITEFUNC_PAUSE` to consume _no_ data and pause the download; resume the download by calling [EasyHandle.Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Resume).

## Remarks
This event handles the [CURLOPT_WRITEFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_WRITEFUNCTION.html) callback if no [DownloadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DownloadStream) is specified. The new data is **discarded** once this event returns. 

You must return the number of bytes that were successfully handled; if the number of bytes handled is different from the number of bytes provided then libcURL will assume that [an error](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEWRITEERROR) has occurred. You may also return the special values `CURL_WRITEFUNC_PAUSE` or `CURL_WRITEFUNC_ERROR`(libcurl >=7.87.0) to pause or cancel the download, respectively.

## See also
* [EasyHandle.DownloadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DownloadStream)
* [EasyHandle.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlWrite)
* [EasyHandle.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)
