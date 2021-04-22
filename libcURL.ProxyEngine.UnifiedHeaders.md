# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).UnifiedHeaders
## Property Declaration
```vbnet
 Dim UnifiedHeaders As Boolean
```

## Remarks
When set to `True` (the default before libcurl 7.42.1), libcurl will send the same request headers to the proxy [as it does to the server](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader). When set to `False` only those headers set with the [SetProxyHeader()](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetProxyHeader) method are sent to the proxy.

## See also
* [CURLOPT_HEADEROPT](https://curl.se/libcurl/c/CURLOPT_HEADEROPT.html) in the libcurl documentation