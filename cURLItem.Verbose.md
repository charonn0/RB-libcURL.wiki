#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Verbose

##Method Signature
```vbnet
 Sub Verbose(Assigns Verbosity As Boolean)
 Function Verbose() As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Verbosity|Boolean|If `True` the `DebugMessage` event will be raised|

##Notes
If set to `True`, libcURL will execute the `DebugMessage` event. **Defaults to `True` when running in the debugger and `False` when not.**

##See also
* [cURLItem.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugMessage)