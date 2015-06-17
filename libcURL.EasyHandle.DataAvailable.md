#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataAvailable

##Event Signature
```vbnet
 Event Function DataAvailable(NewData As String) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|String|The data that is available.|

##Return value
The number of bytes successfully consumed which should be equal to the number of bytes provided. You may also return `CURL_WRITEFUNC_PAUSE` to _consume no data_ and pause the download.

##Notes
This event handles the [CURLOPT_WRITEFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_WRITEFUNCTION.html) callback. It is raised by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback). The new data is _discarded_ once this event returns. 

You must return the number of bytes that were successfully handled; if the number of bytes handled is different from the number of bytes provided then libcURL will assume that an error has occurred.

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlWrite)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)
