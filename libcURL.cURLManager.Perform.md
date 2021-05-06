# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Perform

## Method Signatures
```vbnet
 Sub Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable)
 Function Perform(URL As String, ReadFrom As Readable, WriteTo As Writeable) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to operate upon.|
|ReadFrom|[`Readable`](http://docs.xojo.com/index.php/Readable)| Uploaded data (if any) will be [read](http://docs.xojo.com/index.php/Readable.Read) from this object.|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|Downloaded data (if any) will be [written](http://docs.xojo.com/index.php/Writeable.Write) to this object.|

## Return value
The [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) version of this method returns `True` on success.

## Remarks
This method initiates a generic request against the specified `URL`. Details such as the request method, headers, etc. must already have been set. Retrieval semantics will be inferred unless the transfer has been configured otherwise. Synchronous transfers are performed on the calling thread; asynchronous transfers run on the event loop/main thread. 

If the `URL` parameter is empty (`""`) then the previous URL is reused; if there is no previous URL then the transfer will fail with error code [`CURLE_URL_MALFORMAT`](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEURLMALFORMAT)(3). If the previous transfer involved any sort of redirection then the "previous URL" is the URL enclosed in the final redirect.

`ReadFrom` and/or `WriteTo` may be `Nil`. Beware that the status of being `Nil` has important implications for these streams:
* If `WriteTo` is `Nil` and data is received then this data will be buffered in memory, and may be retrieved by calling [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetDownloadedData) after the transfer completes.
* If `ReadFrom` is `Nil` and data is requested then the transfer will fail with error code [`CURLE_ABORTED_BY_CALLBACK`](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEABORTEDBYCALLBACK)(42).
