#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Lookup

##Method Signatures
```vbnet
 Function Lookup(CookieName As String, CookieDomain As String, StartWith As Integer = 0) As Integer
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieName|String|The name of the cookie to locate|
|CookieDomain|String|The domain name of the cookie to locate|
|StartWith|Integer|Optional. If specified, the index to begin searching at|

##Return value
The index of the cookie found.

##Remarks
Locates the index of the first/next cookie matching the `CookieName` and `CookieDomain` parameters. If `CookieDomain` is "" then all domains match. 
  