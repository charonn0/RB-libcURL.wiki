#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).DownloadComplete

##Event Signature
```vbnet
 Event Sub DownloadComplete(BytesRead As Integer)
```

-##Parameters
-|Name|Type|Comment|
-|----|----|-------|
-|BytesRead|Integer|The total number of bytes that were downloaded.|

##Notes
Raised after the transfer is complete if `1` or more bytes were downloaded.