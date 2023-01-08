# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).SetCookie

## Method Signature
```realbasic
 Function SetCookie(Name As String, Value As String, Domain As String, Expires As Date = Nil, Path As String = "", HTTPOnly As Boolean = False) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the cookie.|
|Value|String|The value of the cookie.|
|Domain|String|The [domain](https://github.com/charonn0/RB-libcURL/wiki/examples/protocols/HTTP-Cookies#domain-name-matching) of the cookie.|
|Expires|Date|Optional. If specified, the expiration date of the cookie.|
|Path|String|Optional. If specified, the path of the cookie.|
|HTTPOnly|Boolean|Optional. If specified, whether the cookie shall have the `httpOnly` flag.|

## Return value
Returns `True` if the cookie was set successfully.

## Remarks
Sets or updates a cookie. The cookie engine must be enabled.

## See also
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.SetCookie)