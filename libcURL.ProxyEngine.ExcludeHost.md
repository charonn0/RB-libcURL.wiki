# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).ExcludeHost

## Method Signature
```realbasic
 Function ExcludeHost(Hostname As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Hostname|String|A hostname which should be excluded from proxying|

## Return value
Returns `True` if the operation succeeded. 

## Remarks
Specify the hostname only; i.e. if the URL is `http://www.example.com/index.html` then `www.example.com` is the hostname.

If the `Hostname` has a leading period then all subdomains of that domain are included, such that `.example.com` will disable proxying for both `www.example.com` and `foo.example.com`.

IPv6 literal addresses must be given _without_ enclosing brackets. IPv6 literal addresses are compared as strings, so they will only match if the representations are the same: `::1` might be the same IP address as `::0:1` but they are not considered equal by the proxy engine.

## See also
* [ProxyEngine.IncludeHost](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.IncludeHost)

