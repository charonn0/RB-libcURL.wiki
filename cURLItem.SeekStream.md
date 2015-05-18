#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).SeekStream

##Event Signature
```vbnet
 Event Function SeekStream(Offset As Integer) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Integer|The offset from `0` to which the file pointer should be moved.|

##Return value
Return `0` on success, `1` to cause the operation to fail or `2` to indicate that while the seek failed, libcURL is free to work around the problem if possible. 

##Notes
The `Offset` parameter specifies the distance, in bytes, from the beginning of the stream.

##See also
* [cURLItem.curlSeek](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlSeek)
* [cURLItem.SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekCallback)