# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).RemoveTransfer

## Method Signature
```realbasic
 Function RemoveTransfer(Transfer As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

## Return value
Returns `True` if the operation succeeded. Check [ShareHandle.LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError) for the error number if this method returns `False`.

## Remarks
Removes the easy handle from the share.

## See also
* [ShareHandle.AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddTransfer)