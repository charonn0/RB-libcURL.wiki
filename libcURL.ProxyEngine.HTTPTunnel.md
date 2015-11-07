#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).HTTPTunnel
##Property Declaration
```vbnet
 Dim HTTPTunnel As Boolean
```

##Remarks
If `True`, then libcURL will tunnel through the proxy instead of merely using it. If you don't know the difference then you probably should leave this set to `False`.

##See also
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Type)
* [CURLOPT_HTTPPROXYTUNNEL](http://curl.haxx.se/libcurl/c/CURLOPT_HTTPPROXYTUNNEL.html) in the libcURL documentation. 