#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Expiry

##Method Signatures
```vbnet
 Function Expiry(Index As Integer) As Date
 Sub Expiry(Index As Integer, Assigns NewExpiry As Date)
```
##Parameters
###`Value(Integer)`
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the cookie to get. The first cookie is at Index `0`|

###`Value(Integer, String)`
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the cookie to get. The first cookie is at Index `0`|
|NewValue|String|The new expiration date for the cookie|

##Return value
The cookie expiry, or NIL if a session cookie.

##Remarks
Gets and sets the expiration date of the cookie at `Index`.

##See also
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)
* [CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).[StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.StringValue)