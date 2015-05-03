#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Progress

##Event Signature
```vbnet
 Event Function Progress(dlTotal As UInt64, dlnow As UInt64, ultotal As UInt64, ulnow As UInt64) As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|dlTotal|UInt64|The total number of bytes libcURL expects to download in this transfer.|
|dlNow|UInt64|The number of bytes downloaded so far.|
|ulTotal|UInt64|The total number of bytes libcURL expects to upload in this transfer.|
|ulNow|UInt64|The number of bytes uploaded so far.|
##Notes

##Return value
Return `True` to **abort** the transfer.

##See also
* [cURLItem.curlProgress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlProgress)
* [cURLItem.HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback)
* [cURLItem.curlProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlProgressCallback)