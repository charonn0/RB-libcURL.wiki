# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).Head

## Method Signatures
```vbnet
 Function Head(URL As String) As Boolean
 Sub Head(URL As String)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|URL|`String`|The [RFC 3986](http://tools.ietf.org/html/rfc3986) URI to get headers for.|

## Return value
The [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) version of this method returns `True` on success..

## Remarks
Performs a header-only operation using protocol-appropriate semantics (http `HEAD`, etc.) Once the transfer completes, you may access the headers by calling [cURLClient.GetResponseHeaders](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetResponseHeaders).

If the `URL` parameter is empty (`""`) then the previous URL is reused; if there is no previous URL then the transfer will fail with error code [`CURLE_URL_MALFORMAT`](http://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLEURLMALFORMAT)(3). If the previous transfer involved any sort of redirection then the "previous URL" is the URL enclosed in the final redirect.

## See also
* [cURLClient.Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Get)
* [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)
* [cURLClient.Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Put)