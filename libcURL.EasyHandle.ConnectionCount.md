# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ConnectionCount(Deprecated)

## Method Signature
```vbnet
 Function ConnectionCount() As Integer
```

## Return value
The number of sockets employed by the easy handle which have not yet disconnected. libcURL will attempt to reuse connections, so this may be greater-than zero even after a transfer has completed.

## Remarks
This method has been deprecated and will be removed in a future version.