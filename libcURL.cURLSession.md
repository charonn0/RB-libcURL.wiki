# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLSession

## Class Declaration
```realbasic
 Protected Class cURLSession
```

## Remarks
This class is a generic libcURL client. Use one of the overloaded [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform) methods to begin processing a transfer. 

This class can perform both synchronous and asynchronous requests, depending on which version of `Perform` is called. Synchronous versions return `True` on success. Asynchronous methods do not return a value.

Synchronous requests will be performed on the calling thread; asynchronous requests will be performed on the main event loop. The event loop must be allowed to run in order for asynchronous transfers to operate.

This class uses one [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) and one [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) to perform all transfers, and only one transfer can be processed at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

The EasyHandle is configured with options that are not the defaults for EasyHandle:
* [FollowRedirects](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowRedirects) is set to `True`. 
* [AutoReferer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoReferer) is set to `True`. 
* [CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile) or [CA_List](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_List) is set to [Mozilla's CA list](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File). 
* If compression is available then HTTP requests will [request compression](http://curl.haxx.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html).
* [UseErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer) is set to `True`. The [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer) provides human-friendly descriptions for most errors.

## Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Error)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.TransferComplete)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Progess)

## Methods
* [Abort](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Abort)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Constructor)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetInfo)
* [GetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetOption)
* [~~GetResponseHeaders~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetResponseHeaders)
* [~~GetStatusCode~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.GetStatusCode)
* [IsOptionSet](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.IsOptionSet)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Perform)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Resume)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetOption)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetRequestMethod)
* [SetUploadData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetUploadData)

## Properties
* [Cookies As libcURL.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Cookies)
* [EasyHandle As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.EasyHandle)
* [~~EasyItem As libcURL.EasyHandle~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.EasyItem)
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

## See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient)