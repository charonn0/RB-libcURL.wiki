# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).GetCookie

## Method Signature
```realbasic
 Function GetCookie(Name As String, Domain As String) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the cookie to get.|
|Domain|String|The [domain](https://github.com/charonn0/RB-libcURL/wiki/examples/protocols/HTTP-Cookies#domain-name-matching) of the cookie to get.|

## Return value
The value of the cookie named `Name` set for host `Domain`, or the empty string ("") if no cookie is found.

## See also
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Value)
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)