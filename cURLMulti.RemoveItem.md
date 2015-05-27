#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).RemoveItem

##Method Signature
```vbnet
 Function RemoveItem(Item As cURLItem) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)|The `cURLItem` to be removed|

##Return value
Returns `True` if the operation succeeded. Check [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_multi_remove_handle](http://curl.haxx.se/libcurl/c/curl_multi_remove_handle.html). Pass a cURLItem that no longer should be managed by the multistack. This method is called automatically before the [`TransferComplete`](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.TransferComplete) event is raised.

##See also
* [cURLMulti.AddItem](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.AddItem)