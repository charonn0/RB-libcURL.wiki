# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).RemoveTransfer

## Method Signature
```realbasic
 Sub RemoveTransfer(Transfer As EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

## Remarks
Removes the specified `EasyHandle` from the `MultiHandle`. If there no more `EasyHandles` then the `PerformTimer` is deactivated. This method is called automatically before the [`TransferComplete`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.TransferComplete) event is raised.

## See also
* [MultiHandle.AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddTransfer)
* [MultiHandle.HasTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HasTransfer)
* [curl_multi_remove_handle](http://curl.haxx.se/libcurl/c/curl_multi_remove_handle.html) in the libcurl documentation.