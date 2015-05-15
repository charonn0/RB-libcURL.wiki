#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).UploadComplete

##Event Signature
```vbnet
 Event Sub UploadComplete(BytesWritten As Integer)
```

-##Parameters
-|Name|Type|Comment|
-|----|----|-------|
-|BytesWritten|Integer|The total number of bytes that were uploaded|

##Notes
Raised after the transfer is complete if `1` or more bytes were uploaded.