#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).RemoveItem

##Method Signature
```vbnet
 Function RemoveItem(Item As EasyHandle) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

##Return value
Returns `True` if the operation succeeded. Check [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

##Notes
Calls [curl_multi_remove_handle](http://curl.haxx.se/libcurl/c/curl_multi_remove_handle.html). Pass a EasyHandle that no longer should be managed by the multistack. This method is called automatically before the [`TransferComplete`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.TransferComplete) event is raised.

Under no circumstances should `RemoveItem` be called from `EasyHandle` or `MultiHandle` events. Doing so will raise an **IllegalLockingException**.

##See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddItem)