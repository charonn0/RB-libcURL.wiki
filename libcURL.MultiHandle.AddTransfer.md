# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).AddTransfer

## Method Signature
```realbasic
 Sub AddTransfer(Transfer As EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be added|

## Remarks
Calls [curl_multi_add_handle](http://curl.haxx.se/libcurl/c/curl_multi_add_handle.html). Pass an EasyHandle that is ready to begin its transfer. An `EasyHandle` may belong to only one `MultiHandle` at a time.

Once all items have been added, call [MultiHandle.Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform) to begin the transfer(s).