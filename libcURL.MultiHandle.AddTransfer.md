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
Add an `EasyHandle` to the `MultiHandle`. The `EasyHandle` should have all of its options already set and ready to go. An `EasyHandle` may belong to only one `MultiHandle` object at a time. Passing an owned `EasyHandle` will raise an exception.

Once all items have been added, start calling [MultiHandle.PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce) to begin the transfer(s).

## See also
* [MultiHandle.RemoveTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveTransfer)
* [MultiHandle.HasTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.HasTransfer)
* [curl_multi_add_handle](http://curl.haxx.se/libcurl/c/curl_multi_add_handle.html) in the libcurl documentation