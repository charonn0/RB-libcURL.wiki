# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).WriteCookies

## Method signature
```realbasic
 Function WriteCookies(CookieFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieFile|FolderItem|A file to save cookies into. Specify `Nil` to flush cookies to the most recently specified file.|

## Return value
Returns true if the operation succeeded; if it returns false then check EasyHandle.LastError.


## Remarks
Tells libcurl to write all of the cookies it knows about into the specified file. If the file doesn't exist then it will be created. Cookies will be written automatically when the EasyHandle is destroyed; to immediately flush cookies to the most recently specified file pass `Nil`.

## See also
* [CookieEngine.Enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Enabled)
* [CookieEngine.ReadCookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.ReadCookies)
* [CURLOPT_COOKIEJAR](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEJAR.html) in the libcURL documentation.
