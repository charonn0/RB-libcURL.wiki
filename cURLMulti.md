# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLMulti

##Class Declaration
```vbnet 
 Protected Class libcURL.cURLMulti
 Inherits libcURL.cURLHandle
 Implements ErrorHandler
```

##Notes
This class implements the [curl_multi API](http://curl.haxx.se/libcurl/c/libcurl-multi.html). A curl_multi "stack" can manage one or more
`cURLItems`. Once all desired `cURLItems` have been added, you may call `cURLMulti.Perform` (instead of `cURLItem.Perform`) to begin the transfer(s).

Calling `cURLMulti.Perform` will activate a timer which calls `curl_multi_perform` on the multistack until
there are no more items. Calling `cURLMulti.PerformOnce` runs a portion of the transfers on the calling thread. Items are automatically removed when they finish.

`cURLItems` may be added and removed only if the item is not processing an active transfer. Once added, `cURLMulti` will maintain a (RB) reference to the `cURLItem` and you should not call any methods/set any properties on the `cURLItem` until it is removed from the multistack (either with the `RemoveItem` method or automatically just before the `TransferComplete` event.)

A `cURLItem` added to a multistack will behave exactly as it would had it not been added, including raising
events in response to libcURL callback functions, but without blocking the thread.

If the stack is not being processed, calling `Perform` will begin processing the stack. If the stack is already being processed calling `Perform` will update the `PerformTimer` period with libcURL's best estimate of an optimum interval. 

Using a multistack allows single-threaded apps (like RB apps) to use libcURL in a non-blocking manner.

##Event Definitions
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.TransferComplete)

##Methods
* [AddItem](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.AddItem)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform)
* [PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.PerformOnce)
* [QueryInterval](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.QueryInterval)
* [RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.RemoveItem)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.SetOption)

##Properties
* [Instances As Dictionary](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Instances)

##Class Interfaces
* [ErrorHandler](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ErrorHandler)

##See also
* [cURLShare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLShare)
