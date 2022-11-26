# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).AddItem ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddTransfer))

## Method Signature
```realbasic
 Function AddItem(Item As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be added|

## Return value
Returns `True` if the operation succeeded. Check [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
This method has been deprecated in favor of [MultiHandle.AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddTransfer).

Calls [curl_multi_add_handle](http://curl.haxx.se/libcurl/c/curl_multi_add_handle.html). Pass an EasyHandle that is ready to begin its transfer. An `EasyHandle` may belong to only one `MultiHandle` at a time.

Once all items have been added, call [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform) to begin the transfer(s).