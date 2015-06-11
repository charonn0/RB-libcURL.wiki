# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MultiHandle

##Class Declaration
```vbnet 
 Public Class MultiHandle
 Inherits libcURL.cURLHandle
```

##Notes
This class implements the [curl_multi API](http://curl.haxx.se/libcurl/c/libcurl-multi.html). A curl_multi "stack" can manage one or more
[`EasyHandles`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle). Once all desired `EasyHandles` have been added, you may call `MultiHandle.Perform` (instead of `EasyHandle.Perform`) to begin the transfer(s).

Calling `MultiHandle.Perform` will activate a timer which calls `curl_multi_perform` on the multistack until
there are no more items. Calling `MultiHandle.PerformOnce` runs a portion of the transfers on the calling thread. Items are automatically removed when they finish.

`EasyHandles` may be added and removed only if the item is not processing an active transfer. Once added, `MultiHandle` will maintain a (RB) reference to the `EasyHandle` and you should not call any methods/set any properties on the `EasyHandle` until it is removed from the multistack (either with the `RemoveItem` method or automatically just before the `TransferComplete` event.)

A `EasyHandle` added to a multistack will behave exactly as it would had it not been added, including raising
events in response to libcURL callback functions, but without blocking the thread.

If the stack is not being processed, calling `Perform` will begin processing the stack. If the stack is already being processed calling `Perform` will update the `PerformTimer` period with libcURL's best estimate of an optimum interval. 

Using a multistack allows single-threaded apps (like RB apps) to use libcURL in a non-blocking manner.

##Event Definitions
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.TransferComplete)

##Methods
* [AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddItem)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Operator_Compare)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)
* [PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce)
* [QueryInterval](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.QueryInterval)
* [RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveItem)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.SetOption)

##Properties
* [Instances As Dictionary](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Instances)

##See also
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle)
