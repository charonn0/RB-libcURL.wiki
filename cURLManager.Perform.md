#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/cURLManager).Perform

##Method Signatures
```vbnet
 Sub Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable)
 Function Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to operate upon.|
|ReadFrom|[`Readable`](http://docs.xojo.com/index.php/Readable)| Uploaded data (if any) will be read from this object.|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|Optional. Downloaded data (if any) will be [written](http://docs.xojo.com/index.php/Writeable.Write) to this object. If this parameter is `Nil` then use [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData).|

##Return value
The [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) version of this method returns a Boolean indicating success.

##Remarks
Initiates a request against the specified `URL`. Retrieval semantics will be inferred unless the EasyHandle is configured for uploading. Synchronous transfers are performed on the calling thread; asynchronous transfers run on the event loop/main thread. 

`ReadFrom` and/or `WriteTo` may be `Nil`. Beware that the status of being `Nil` has important implications for these streams:
* If `WriteTo` is `Nil` and data is received then this data will be buffered in memory, and may be retrieved by calling [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/cURLManager.GetDownloadedData) after the transfer completes.
* If `ReadFrom` is `Nil` and data is requested then the transfer will be [**aborted**](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEABORTEDBYCALLBACK).
