# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Reload

## Method Signatures
```realbasic
 Function Reload() As Boolean
```
## Return value
Returns true if the operation succeeded; if it returns false then check EasyHandle.LastError.

## Remarks
Reloads the cookie list from the files previously specified to `ReadCookies`. 

## See also
* [CookieEngine.Enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Enabled)
* [CookieEngine.ReadCookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.ReadCookies)
* [CURLOPT_COOKIELIST](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIELIST.html) in the libcURL documentation.