# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLManager

##Class Declaration
```vbnet
 Class cURLManager
```

##Notes
This class is a generic libcURL client. Use one of the overloaded [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform) methods to begin processing a transfer. 

This class can perform both [**synchronous** and **asynchronous**](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) requests, depending on which version of `Perform` is called. Synchronous versions return a Boolean indicating success. Asynchronous methods do not return a value.

Synchronous requests will be performed on the calling thread; asynchronous requests will be performed on the main event loop. The event loop must be allowed to run in order for asynchronous transfers to operate.

##Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Error)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.TransferComplete)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Progess)

##Methods
* [ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.ClearFormData)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Constructor)
* [EasyItem](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.EasyItem)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetInfo)
* [GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetResponseHeaders)
* [GetStatusCode](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetStatusCode)
* [IsTransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.IsTransferComplete)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform)
* [SetFormData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetFormData)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetOption)
* [SetRequestHeaders](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetRequestHeaders)

##See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient)