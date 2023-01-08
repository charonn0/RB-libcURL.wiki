# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).GetCookie

## Method Signature
```realbasic
 Function GetCookie(Name As String, Domain As String) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the cookie to get|
|Domain|String|The domain name of the cookie to get|

## Return value
The value of the cookie, or `""` if no cookies match.

## Remarks
Finds the cookie matching the `Name` and `Domain` parameters. If `Domain` is `""` then all domains match. If `Name` is `""` then all cookies for `Domain` match.

## See also
* [cURLSession.SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.SetCookie)
* [cURLSession.Cookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Cookies)
* [CookieEngine.Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)
* [HTTP Cookies example](https://github.com/charonn0/RB-libcURL/wiki/examples/protocols/HTTP-Cookies#read-a-cookie)