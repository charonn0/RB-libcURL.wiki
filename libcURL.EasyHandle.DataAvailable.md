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
The number of bytes successfully consumed which should be equal to the number of bytes provided. You may also return `CURL_WRITEFUNC_PAUSE` to pause the transfer.

##Notes
This event is raised in response to libcURL invoking [EasyHandle.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback). The new data is _discarded_ once this event returns. 

You must return the number of bytes that were successfully handled; if the number of bytes handled is different from the number of bytes provided then libcURL will assume that an error has occurred.

##See also
* [EasyHandle._curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlWrite)
* [EasyHandle.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)
* [EasyHandle.cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)