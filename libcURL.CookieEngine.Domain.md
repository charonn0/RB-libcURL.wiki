# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Domain

## Method Signature
```realbasic
 Function Domain(Index As Integer) As String
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the cookie to get. The first cookie is at Index `0`|

## Return value
Returns the domain name associated with the cookie at `Index`. If no domain name was specified with the cookie then this method returns `"unknown"`. This method returns the domain as stored by libcURL, which may include a preceding dot (e.g. `www.example.com` might be stored as `.www.example.com`)

## See also
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.StringValue)