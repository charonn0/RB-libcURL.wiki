#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).Abort

##Method Signature
```vbnet
 Sub Abort()
```

##Remarks
Aborts the current transfer by automatically returning `True` from the [Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Progess) event the next time it is raised. If no transfer is in progress then this method has no effect.