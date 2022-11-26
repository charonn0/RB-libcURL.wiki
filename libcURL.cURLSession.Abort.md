# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).Abort

## Method Signature
```realbasic
 Sub Abort()
```

## Remarks
Aborts the current transfer by automatically returning `True` from the [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Progess) event the next time it is raised. If no transfer is in progress or if the [Progress event has been disabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent) then this method has no effect.