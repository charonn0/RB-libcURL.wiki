# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).AddItem ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddTransfer))

## Method Signature
```realbasic
 Function AddItem(Item As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be added|

## Return value
Returns `True` if the operation succeeded. Check the [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) property of the `Item` for the error number if this method returns `False`.

## Remarks
This method has been deprecated in favor of [ShareHandle.AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddTransfer).

Adds the `Item` to the share.

## See also
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveItem)
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 