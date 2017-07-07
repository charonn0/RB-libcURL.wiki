# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Yield

## Property declaration
```vbnet
 Dim Yield As Boolean
```

## Remarks
When set to `True` (default), synchronous transfers will periodically explicitly yield to other threads. Setting this to `False` can noticeably increase transfer speed at the expense of locking up the app/thread.
