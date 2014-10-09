#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).TransferComplete

##Event Signature
```vbnet
 Event Sub TransferComplete(easyitem As cURLItem)
```

##Notes
This event is raised when a cURLItem added to a `cURLMulti` stack has completed its transfer (successfully or not.) The finished `cURLItem` is passed as `easyitem`. The `easyitem` is removed from the multistack automatically _before_ this event is raised.

Be aware that calling any method or setting any property on `easyitem` will **overwrite** `easyitem.LastError`, which contains the result code for the transfer.

##See also
* [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform)