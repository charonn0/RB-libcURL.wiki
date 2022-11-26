# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).HasTransfer

## Method Signature
```realbasic
 Function HasTransfer(Transfer As EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be checked for membership in this multihandle.|

## Return value
Returns `True` if the multihandle currently owns the specified EasyHandle.
