# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLClient

## Class Declaration
```vbnet
 Global Class cURLClient
 Inherits libcURL.cURLManager
```

## Remarks
This class is a general purpose libcURL client derived from the slightly-less user-friendly [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager) class. You may use an instance of `cURLClient` anywhere a `cURLManager` is [expected](https://en.wikipedia.org/wiki/Liskov_substitution_principle). 

An instance of `cURLClient` is a self-contained "session". It maintains its own caches, options, connections, cookies, etc., and can operate on one URL at a time. No previous experience with libcURL is necessary to use this class. Transfers are initiated by calling one of the overloaded request methods :
* [`Get`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get) for downloading
* [`Put`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put) for uploading
* [`Head`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Head) for a headers-only operation
* [`Post`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post) for HTTP forms.

The names of these methods are borrowed from HTTP but do not imply HTTP as the protocol (except Post. See also: [`cURLClient.Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Perform)). That being said, HTTP is assumed unless the URL or other options indicate a different protocol. You should always specify the protocol in the URL to avoid confusion.

This class can perform both [synchronous and asynchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) transfers, depending on which version of a method is called: synchronous versions return `True` on success; asynchronous versions do not return a value.

Synchronous requests will be performed on the calling thread and will occasionally explicitly [yield to allow other threads to run](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Yield). Asynchronous requests will be performed on the main event loop; in console applications this means you must [pump the event loop manually](https://docs.xojo.com/index.php/ConsoleApplication.DoEvents).

Each instance of cURLClient can process one transfer at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

## Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Error)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Progess)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.TransferComplete)

## Methods
* [Abort](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Abort)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Close)
* [Cookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Cookies)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Constructor)
* [Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetInfo)
* [GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetResponseHeaders)
* [GetStatusCode](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetStatusCode)
* [Head](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Head)
* [IsTransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.IsTransferComplete)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.LastError)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Perform)
* [Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)
* [Proxy](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Proxy)
* [Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put)
* [RequestHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.RequestHeaders)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Reset)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetOption)
* [~~SetRequestHeader~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetRequestHeader)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetRequestMethod)
* [SetUploadData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetUploadData)

## Properties
* [EasyItem As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.EasyItem)
* [HTTPAuthenticationMethod As libcURL.HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.HTTPAuthenticationMethod)
* [HTTPVersion As libcURL.HTTPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.HTTPVersion)
* [IsSSLCertOK As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.IsSSLCertOK)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Password)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Username)
* [Yield As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Yield)

## Examples
* [HTTP GET](https://github.com/charonn0/RB-libcURL/wiki/HTTP-GET-Example)
* [HTTP POST](https://github.com/charonn0/RB-libcURL/wiki/HTTP-POST-Example)
* [FTP Download](https://github.com/charonn0/RB-libcURL/wiki/FTP-Download-Example)
* [FTP Upload](https://github.com/charonn0/RB-libcURL/wiki/FTP-Upload-Example)

## See also
* [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager)