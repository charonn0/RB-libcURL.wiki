#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DataNeeded

##Event Signature
```vbnet
 Event Function DataNeeded(Buffer As MemoryBlock) As Integer
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|A fixed-size buffer into which uploaded data should be copied.|

##Return value
The number of bytes actually copied.

##Notes
This event is raised in response to libcURL invoking [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback). This event means that the upload stream requires additional data. 

Fill the passed `MemoryBlock` with the next chunk of data. The `Size` of the `MemoryBlock` indicates the **maximum** amount of data requested.  Return the size **actually** read (in bytes,) or `0` to indicate the end of the stream. You may also return `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE` to abort or pause the transfer, respectively.

##See also
* [cURLItem.curlRead](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlRead)
* [cURLItem.ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback)
* [cURLItem.cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCallback)