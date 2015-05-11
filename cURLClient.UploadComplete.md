#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).UploadComplete

##Event Signature
```vbnet
 Event Sub UploadComplete(ReadFrom As Readable)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|ReadFrom|Readable|An object which implements the Readable interface.|

##Notes
The `ReadFrom` parameter is a reference to the same object which was passed to `Put`.

