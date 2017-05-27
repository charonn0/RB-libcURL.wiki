# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).ReadCookies

## Method signature
```vbnet
 Sub ReadCookies(CookieFile As FolderItem)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieFile|FolderItem|A file to save cookies into. Specify `Nil` to flush cookies to the most recently specified file.|

## Return value
Returns true if the operation succeeded; if it returns false then check EasyHandle.LastError.


## Remarks
Reads cookies from a file and adds them to the cookie list. Calling this multiple times simply adds more cookies. To write the cookie list to a file, use the WriteCookies method.

## See also
* [CookieEngine.Enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Enabled)
* [CookieEngine.Reload](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Reload)
* [CookieEngine.WriteCookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.WriteCookies)
* [CURLOPT_COOKIEFILE](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEFILE.html) in the libcURL documentation.