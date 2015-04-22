#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).AddItem

##Method Signature
```vbnet
 Function AddItem(Item As cURLItem) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)|The `cURLItem` to be added|

##Return value
Returns `True` if the operation succeeded. Check [cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_multi_add_handle](http://curl.haxx.se/libcurl/c/curl_multi_add_handle.html). Pass a cURLItem that is ready to begin its transfer.

Once all items have been added, call [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform) to begin the transfer(s).