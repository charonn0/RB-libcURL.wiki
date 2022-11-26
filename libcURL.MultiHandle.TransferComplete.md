# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).TransferComplete

## Event Signature
```realbasic
 Event Sub TransferComplete(Transfer As EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Transfer|[`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The transfer that has completed.|

## Remarks
This event is raised when an `EasyHandle` has completed its transfer (successfully or not.) The finished `EasyHandle` is passed as `Transfer`. The `Transfer` is [removed](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveTransfer) automatically _before_ this event is raised.

Be aware that calling any method or setting any property on `Transfer` will **overwrite** `Transfer.LastError`, which contains the result code for the transfer.

## See also
* [MultiHandle.Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)