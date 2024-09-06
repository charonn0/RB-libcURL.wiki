# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLClient

## Class Declaration
```realbasic
 Global Class cURLClient
 Inherits libcURL.cURLSession
```

## Remarks
This class is a general purpose libcURL client derived from the slightly-less user-friendly [cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession) class. You may use an instance of `cURLClient` anywhere a `cURLSession` is [expected](https://en.wikipedia.org/wiki/Liskov_substitution_principle). 

An instance of `cURLClient` is a self-contained "session". It maintains its own caches, options, connections, cookies, etc., and can operate on one URL at a time. No previous experience with libcURL is necessary to use this class. Transfers are initiated by calling one of the overloaded request methods :
* [`Get`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get) for downloading
* [`Put`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put) for uploading
* [`Head`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Head) for a headers-only operation
* [`Post`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post) for HTTP forms.

The names of these methods are borrowed from HTTP but do not imply HTTP as the protocol (except Post. See also: [`cURLClient.Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform)). That being said, HTTP is assumed unless the URL or other options indicate a different protocol. You should always specify the protocol in the URL to avoid confusion.

This class can perform both synchronous and asynchronous transfers, depending on which version of a method is called: synchronous versions return `True` on success; asynchronous versions do not return a value.

Synchronous requests will be performed on the calling thread and will occasionally explicitly [yield to allow other threads to run](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Yield). Asynchronous requests will be performed on the main event loop; in console applications this means you must [pump the event loop manually](https://documentation.xojo.com/api/language/consoleapplication.html#consoleapplication-doevents).

Each instance of cURLClient can process one transfer at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

## Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Error)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Progess)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.TransferComplete)

## Methods
* [Abort](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Abort)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Constructor)
* [**Get**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetInfo)
* [GetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetOption)
* [~~GetResponseHeaders~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetResponseHeaders)
* [**Head**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Head)
* [IsOptionSet](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.IsOptionSet)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Pause)
* [**Perform**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform)
* [**Post**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)
* [**Put**](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Resume)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetOption)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetRequestMethod)
* [SetUploadData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetUploadData)

## Properties
* [Cookies As libcURL.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Cookies)
* [EasyHandle As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.EasyHandle)
* [HTTPAuthenticationMethod As libcURL.HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.HTTPAuthenticationMethod)
* [HTTPVersion As libcURL.HTTPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.HTTPVersion)
* [IsSSLCertOK As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.IsSSLCertOK)
* [IsTransferComplete As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.IsTransferComplete)
* [LastError As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.LastError)
* [LastErrorMessage As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.LastErrorMessage)
* [LastStatusCode As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.LastStatusCode)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Password)
* [Proxy As libcURL.ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Proxy)
* [RequestHeaders As libcURL.RequestHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.RequestHeaders)
* [ResponseHeaders As libcURL.ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.ResponseHeaders)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Username)
* [Yield As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Yield)

## Examples
* [HTTP GET](https://github.com/charonn0/RB-libcURL/wiki/HTTP-GET-Example)
* [HTTP POST](https://github.com/charonn0/RB-libcURL/wiki/HTTP-POST-Example)
* [FTP Download](https://github.com/charonn0/RB-libcURL/wiki/FTP-Download-Example)
* [FTP Upload](https://github.com/charonn0/RB-libcURL/wiki/FTP-Upload-Example)

## See also
* [cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession)