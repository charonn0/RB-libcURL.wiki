# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLManager

##Class Declaration
```vbnet
 Class cURLManager
```

##Remarks
This class is a generic libcURL client. Use one of the overloaded [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform) methods to begin processing a transfer. 

This class can perform both [**synchronous** and **asynchronous**](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) requests, depending on which version of `Perform` is called. Synchronous versions return `True` on success. Asynchronous methods do not return a value.

Synchronous requests will be performed on the calling thread; asynchronous requests will be performed on the main event loop. The event loop must be allowed to run in order for asynchronous transfers to operate.

This class uses one [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) and one [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) to perform all transfers, and only one transfer can be processed at a time. Attempting to initiate a new transfer before the previous transfer completes will raise a [cURLException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLException) with error number [`CURLM_ADDED_ALREADY` (7)](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMADDEDALREADY).

The EasyHandle is configured with options that are not the defaults for EasyHandle:
* [FailOnServerError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError) is set to `True`
* [FollowRedirects](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowRedirects) is set to `True`
* [AutoReferer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoReferer) is set to `True`
* [CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile) is set to [libcURL.Default_CA_File](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File)
* If zlib is available then HTTP requests will [request compression](http://curl.haxx.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html).

##Event Definitions
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.DebugMessage)
* [Error](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Error)
* [TransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.TransferComplete)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Progess)

##Methods
* [Abort](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Abort)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Close)
* [Cookies](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Cookies)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Constructor)
* [GetCookie](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetCookie)
* [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetInfo)
* [GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetResponseHeaders)
* [GetStatusCode](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetStatusCode)
* [IsTransferComplete](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.IsTransferComplete)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.LastError)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Perform)
* [Proxy](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.Proxy)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetCookie)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetOption)
* [SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetRequestHeader)
* [SetRequestMethod](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.SetRequestMethod)

##Properties
* [EasyItem As libcURL.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.EasyItem)
* [IsSSLCertOK As Boolean](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.IsSSLCertOK)

##See also
* [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient)