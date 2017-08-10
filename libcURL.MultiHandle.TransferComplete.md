# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).TransferComplete

## Event Signature
```vbnet
 Event Sub TransferComplete(Easyitem As EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|EasyItem|[`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The transfer that has completed.|

## Remarks
This event is raised when an `EasyHandle` has completed its transfer (successfully or not.) The finished `EasyHandle` is passed as `Easyitem`. The `Easyitem` is [removed](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveItem) automatically _before_ this event is raised.

Be aware that calling any method or setting any property on `Easyitem` will **overwrite** `Easyitem.LastError`, which contains the result code for the transfer.

## See also
* [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)