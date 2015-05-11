#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).DownloadComplete

##Event Signature
```vbnet
 Event Sub DownloadComplete(WrittenTo As Writeable)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|WrittenTo|Writeable|An object which implements the Writeable interface.|

##Notes
The `WrittenTo` parameter is a reference to the same object which was passed to `Get`.

