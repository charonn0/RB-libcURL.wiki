# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MultiHandle

## Class Declaration
```realbasic 
 Protected Class MultiHandle
 Inherits libcURL.cURLHandle
```

## Remarks
This class wraps the [curl_multi API](http://curl.haxx.se/libcurl/c/libcurl-multi.html). A curl_multi "stack" can manage one or more
[`EasyHandles`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle), with each `EasyHandle` corresponding to a single transfer. Once all desired transfers have been added, you may call `MultiHandle.Perform` (instead of `EasyHandle.Perform`) to begin the transfer(s).

Calling `MultiHandle.Perform` asynchronously performs all of the transfers in the multistack until
they complete, error out, or are explicitly removed. Calling `MultiHandle.PerformOnce` synchronously performs a portion of the transfers on the calling thread. In both cases transfers are automatically removed when they finish or error out.

`EasyHandles` may be added and removed at any point during a transfer. Once added, the `MultiHandle` will maintain a (RB) reference to the `EasyHandle` until it is removed (either explicitly or automatically).

An `EasyHandle` added to a multistack will behave exactly as it would had it not been added, including raising
events in response to libcURL callback functions, but without blocking the thread.

Using a multistack allows single-threaded apps (like RB apps) to use libcURL in a non-blocking manner.

## Event Definitions
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.TransferComplete)

## Methods
* [~~AddItem~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddItem)
* [AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddTransfer)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [HasTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.HasTransfer)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Operator_Compare)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform)
* [PerformOnce](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.PerformOnce)
* [QueryInterval](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.QueryInterval)
* [~~RemoveItem~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveItem)
* [RemoveTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveTransfer)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.SetOption)

## Properties
* [HTTPMultiplexing As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HTTPMultiplexing)
* [HTTPPipelining As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.HTTPPipelining)

## Example
This example creates two instances of EasyHandle and then adds both of them to a MultiHandle:
```realbasic
  Dim multi As New libcURL.MultiHandle
  Dim easy1 As New libcURL.EasyHandle
  Dim easy2 As New libcURL.EasyHandle

  easy1.URL = "www.example.com/file.html"
  easy2.URL = "www.example.com/image.png"
  
  Dim mb1 As New MemoryBlock(0)
  Dim b1 As New BinaryStream(mb1)
  easy1.DownloadStream = b1
  
  Dim mb2 As New MemoryBlock(0)
  Dim b2 As New BinaryStream(mb2)
  easy2.DownloadStream = b2
  
  Call multi.AddTransfer(easy1)
  Call multi.AddTransfer(easy2)
  
  Do Until Not multi.PerformOnce()
    App.YieldToNextThread
  Loop
  
  b1.Close
  b2.Close
```

## See also
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle)
* [Multiple simultaneous downloads example](https://github.com/charonn0/RB-libcURL/wiki/examples/Multiple-Simultaneous-Transfers)
