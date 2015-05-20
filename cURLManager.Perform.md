#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).Perform

##Method Signature
```vbnet
 Protected Sub Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The URL to get.|
|ReadFrom|`Readable`|An object which implements the `Readable` interface.|
|WriteTo|`Writeable`|An object which implements the `Writeable` interface.|

##Notes
Adds the `EasyItem` to the `MultiItem` and then calls `MultiItem.Perform`.
