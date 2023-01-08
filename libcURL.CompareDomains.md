# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).CompareDomains

## Method Signature
```realbasic
Protected Function CompareDomains(Hostname1 As String, Hostname2 As String, Optional EasyItem As libcURL.EasyHandle) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Hostname1|String|The first domain name|
|Hostname2|String|The second domain name|
|EasyItem|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|Optional. An easy handle to use|

## Return value
Returns `True` if the domains match, otherwise returns False.

## Remarks
Compares `Hostname1` and `Hostname2` to determine whether they belong to the same subdomain. Refer to the [HTTP cookies example](https://github.com/charonn0/RB-libcURL/wiki/examples/protocols/HTTP-Cookies#domain-name-matching) for a discussion of how domains are compared.

libcurl needs a `curl_easy` handle to URLdecode data. If `EasyItem` is not `Nil`, then the `EasyItem` is used; otherwise a new `EasyHandle` is constructed.

## See also
* [CookieEngine.Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)
* [ProxyEngine.IsProxied](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.IsProxied)