# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).RemoveTransfer

## Method Signature
```xojo
 Function RemoveTransfer(Transfer As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

## Return value
Returns `True` if the operation succeeded. Check [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
Calls [curl_multi_remove_handle](http://curl.haxx.se/libcurl/c/curl_multi_remove_handle.html). Pass an EasyHandle that no longer should be managed by the multistack. This method is called automatically before the [`TransferComplete`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.TransferComplete) event is raised.

## See also
* [MultiHandle.AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddTransfer)
* [MultiHandle.HasTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HasTransfer)