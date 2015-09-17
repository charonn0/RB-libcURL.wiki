#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).TransferComplete

##Event Signature
```vbnet
 Event Sub TransferComplete(easyitem As EasyHandle)
```

##Remarks
This event is raised when an EasyHandle added to a `MultiHandle` stack has completed its transfer (successfully or not.) The finished `EasyHandle` is passed as `easyitem`. The `easyitem` is removed from the multistack automatically _before_ this event is raised.

Be aware that calling any method or setting any property on `easyitem` will **overwrite** `easyitem.LastError`, which contains the result code for the transfer.

##See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)