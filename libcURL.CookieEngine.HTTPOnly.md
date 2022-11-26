# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).HTTPOnly

## Method Signature
```realbasic
 Function HTTPOnly(Index As Integer) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the cookie to get. The first cookie is at Index `0`|

## Return value
Returns `True` if the cookie at `Index` should not be available to non-HTTP APIs (e.g. Javascript)

## See also
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)