# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Abort

## Method Signature
```vbnet
 Sub Abort()
```

## Remarks
Aborts the current transfer by automatically returning `True` from the [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Progess) event the next time it is raised. If no transfer is in progress or if the [Progress event has been disabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent) then this method has no effect.