# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLClient

##Class Declaration
```vbnet
 Global Class cURLClient
 Inherits libcURL.cURLManager
```

##Remarks
This class is a simplified libcURL client which is based on the more generic/complex [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager) class. You may use an instance of `cURLClient` anywhere a `cURLManager` is expected. No previous experience with libcURL is necessary to use this class. Transfers are initiated by calling one of the overloaded request methods :
* [`Get`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get) for downloading
* [`Put`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put) for uploading
* [`Head`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head) for a headers-only operation
* [`Post`](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post) for HTTP forms.

The names of these methods are borrowed from HTTP but do not imply HTTP as the protocol (except Post. See also: [`cURLClient.Perform`](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform))

This class can perform both [**synchronous** and **asynchronous**](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) transfers, depending on which version of a method is called: synchronous versions return `True` on success.; asynchronous versions do not return a value.

Synchronous requests will be performed on the calling thread; asynchronous requests will be performed on the main event loop. The event loop must be allowed to run in order for asynchronous transfers to operate. In console applications this means you must [pump the event loop manually](https://docs.xojo.com/index.php/ConsoleApplication.DoEvents).

Each instance of cURLClient can process one transfer at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

##Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Error)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Progess)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.TransferComplete)

##Methods
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Close)
* [Cookies](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Cookies)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Constructor)
* [Get](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Get)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetInfo)
* [GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetResponseHeaders)
* [GetStatusCode](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetStatusCode)
* [Head](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Head)
* [IsTransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.IsTransferComplete)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.LastError)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform)
* [Post](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Post)
* [Proxy](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Proxy)
* [Put](https://github.com/charonn0/RB-libcURL/wiki/cURLClient.Put)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetOption)
* [SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetRequestHeader)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetRequestMethod)

##Properties
* [EasyItem As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.EasyItem)
* [IsSSLCertOK As Boolean](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.IsSSLCertOK)

##Examples
* [HTTP GET](https://github.com/charonn0/RB-libcURL/wiki/HTTP-GET-Example)
* [HTTP POST](https://github.com/charonn0/RB-libcURL/wiki/HTTP-POST-Example)
* [FTP Download](https://github.com/charonn0/RB-libcURL/wiki/FTP-RETR-Example)
* [FTP Upload](https://github.com/charonn0/RB-libcURL/wiki/FTP-STOR-Example)

##See also
* [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager)