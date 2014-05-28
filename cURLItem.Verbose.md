#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Verbose

##Method Signature
```vbnet
 Sub Verbose(Assigns Verbosity As Boolean)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Verbosity|Boolean|If `True` the `DebugMessage` event will be raised|

##Notes
Toggles whether libcURL will execute the `DebugMessage` event. Write only.

##See also
* [cURLItem.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugMessage)