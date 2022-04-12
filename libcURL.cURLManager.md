# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLManager

## Class Declaration
```xojo
 Protected Class cURLManager
```

## Remarks
This class is a generic libcURL client. Use one of the overloaded [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Perform) methods to begin processing a transfer. 

This class can perform both synchronous and asynchronous requests, depending on which version of `Perform` is called. Synchronous versions return `True` on success. Asynchronous methods do not return a value.

Synchronous requests will be performed on the calling thread; asynchronous requests will be performed on the main event loop. The event loop must be allowed to run in order for asynchronous transfers to operate.

This class uses one [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) and one [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) to perform all transfers, and only one transfer can be processed at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

The EasyHandle is configured with options that are not the defaults for EasyHandle:
* [FailOnServerError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError) is set to `True`
* [FollowRedirects](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowRedirects) is set to `True`
* [AutoReferer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoReferer) is set to `True`
* [CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile) is set to [libcURL.Default_CA_File](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File)
* If zlib is available then HTTP requests will [request compression](http://curl.haxx.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html).

## Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Error)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.TransferComplete)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Progess)

## Methods
* [Abort](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Abort)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Constructor)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetInfo)
* [GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetResponseHeaders)
* [~~GetStatusCode~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetStatusCode)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Perform)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Reset)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetOption)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetRequestMethod)
* [SetUploadData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetUploadData)

## Properties
* [Cookies As libcURL.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Cookies)
* [EasyHandle As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.EasyHandle)
* [~~EasyItem As libcURL.EasyHandle~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.EasyItem)
* [HTTPAuthenticationMethod As libcURL.HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.HTTPAuthenticationMethod)
* [HTTPVersion As libcURL.HTTPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.HTTPVersion)
* [IsSSLCertOK As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.IsSSLCertOK)
* [IsTransferComplete As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.IsTransferComplete)
* [LastError As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.LastError)
* [LastStatusCode As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.LastStatusCode)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Password)
* [Proxy As libcURL.ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Proxy)
* [RequestHeaders As libcURL.RequestHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.RequestHeaders)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Username)
* [Yield As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Yield)

## See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient)