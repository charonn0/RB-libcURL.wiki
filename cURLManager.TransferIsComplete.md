#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).TransferIsComplete
##Method Signature
```vbnet
 Function TransferIsComplete() As Boolean
```

##Notes
After a transfer is initiated this method will return `False` until the transfer completes (successfully or not.)