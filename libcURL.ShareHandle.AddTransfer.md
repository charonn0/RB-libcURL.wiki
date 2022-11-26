# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).AddTransfer

## Method Signature
```realbasic
 Function AddTransfer(Transfer As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be added|

## Return value
Returns `True` if the operation succeeded. Check the [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) property of the `Item` for the error number if this method returns `False`.

## Remarks
Adds the `Transfer` to the share.

## See also
* [ShareHandle.RemoveTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveTransfer)
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 