#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).SetRequestHeaders

##Method Signature
```vbnet
 Sub SetRequestHeaders(Headers As InternetHeaders)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Headers|InternetHeaders|The request headers which should be used for the next request, or `NIL`|

##Notes
Subsequent calls to this method will append the headers to the previously set headers. Headers will persist from transfer to transfer. Pass `NIL` to clear all previously set headers.
