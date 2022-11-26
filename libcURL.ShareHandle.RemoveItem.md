# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).RemoveItem ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveTransfer))

## Method Signature
```realbasic
 Function RemoveItem(Item As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

## Return value
Returns `True` if the operation succeeded. Check [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
This method has been deprecated in favor of [ShareHandle.RemoveTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveTransfer). 

Removes the easy handle from the share.

## See also
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddItem)