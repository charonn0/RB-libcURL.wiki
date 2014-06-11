#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).TransferComplete

##Event Signature
```vbnet
 Event Function TransferComplete(easyitem As cURLItem) As Boolean
```

##Notes
This event is raised when a cURLItem added to a `cURLMulti` stack has completed its transfer (successfully or not.) The finished `cURLItem` is passed as `easyitem`. Return `True` to prevent `easyitem` from being automatically removed from the stack (and available for reuse.)

##See also
* [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform)