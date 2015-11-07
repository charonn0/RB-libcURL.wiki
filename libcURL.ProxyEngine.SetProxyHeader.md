#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).SetProxyHeader

##Method Signature
```vbnet
 Function SetProxyHeader(HeaderName As String, HeaderValue As String) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|HeaderName|String|The header name. Pass an empty string to clear all previously set headers|
|HeaderValue|String|The header value. Pass an empty string to clear the named header|

##Return value
Returns `True` on success when adding, editing, or removing individual headers. When deleting all headers by passing an empty `Name`, this method returns `False` on success. 

##Remarks
Specifies an HTTP header which should be sent to the proxy server instead of the origin server. Subsequent calls to this method will append the header to the previously set headers. Headers will persist from transfer to transfer.