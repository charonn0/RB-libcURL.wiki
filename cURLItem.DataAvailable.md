#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataAvailable

##Event Signature
```vbnet
 Event Function DataAvailable(NewData As String) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|String|The data that is available.|

##Return value
The number of bytes successfully consumed which should be equal to the number of bytes provided, or `0` to indicate the end of the stream. You may also return `CURL_WRITEFUNC_PAUSE` to pause the transfer.

##Notes
This event is raised in response to libcURL invoking [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback). The new data is _discarded_ once this event returns. 

You must return the number of bytes that were successfully handled; if the number of bytes handled is different from the number of bytes provided then libcURL will assume that an error has occurred.

##See also
* [cURLItem.curlWrite](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlWrite)
* [cURLItem.WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback)
* [cURLItem.cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCallback)