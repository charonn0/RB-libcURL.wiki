#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).TimeOut

##Property Declaration
```vbnet
 Dim TimeOut As Integer
```

##Notes
The connection timeout in seconds. libcURL will abort the attempt if no connection is established before time expires. If a connection is aborted due to the timeout elapsing [cURLItem.LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.LastError) will be `libcURL.Errors.TIMEOUT` (28). A timeout of zero means no timeout (wait forever) and is the default.
