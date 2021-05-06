# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).Get

## Method Signatures
```vbnet
 Function Get(URL As String, WriteTo As Writeable = Nil) As Boolean
 Sub Get(URL As String, WriteTo As Writeable = Nil)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to get.|
|WriteTo|[`Writeable`](http://docs.xojo.com/index.php/Writeable)|Optional. Downloaded data (if any) will be [written](http://docs.xojo.com/index.php/Writeable.Write) to this object. If this parameter is `Nil` then use [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetDownloadedData).|

## Return value
The [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) version of this method returns `True` on success..

## Remarks
Performs a download using protocol-appropriate semantics (http `GET`, ftp `RETR`, etc.) 

The protocol is inferred by libcURL; explicitly specify the protocol in the `URL` to avoid bad guesses. 

You may optionally pass a `Writeable` object to receive downloaded data. If no object is passed then downloaded data can be retrieved with [GetDownloadedData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetDownloadedData).

If the `URL` parameter is empty (`""`) then the previous URL is reused; if there is no previous URL then the transfer will fail with error code [`CURLE_URL_MALFORMAT`](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEURLMALFORMAT)(3). If the previous transfer involved any sort of redirection then the "previous URL" is the URL enclosed in the final redirect.

## See also
* [cURLClient.Head](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Head)
* [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put)