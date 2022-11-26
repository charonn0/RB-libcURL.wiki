# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).Yield

## Property declaration
```realbasic
 Dim Yield As Boolean
```

## Remarks
When set to `True` (default), synchronous transfers will periodically yield to other threads. Setting this to `False` can noticeably increase transfer speed at the expense of locking up the app/thread.
