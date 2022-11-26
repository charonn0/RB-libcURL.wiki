# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CookieJar ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CookieEngine))

## Property Declaration
```realbasic
 Dim CookieJar As FolderItem
```

## Remarks
This property has been deprecated in favor of [EasyHandle.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CookieEngine).

Gets and sets the local file to be used as cookie storage. If the file already exists then libcURL will read the cookies within and use them in subsequent transfers. New or altered cookies will be written back to the file only *after* the EasyHandle is destroyed; if the file does not exist it will be created.

If this property is set to `Nil` (default) then libcURL will not use cookies.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ClearSessionCookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearSessionCookies)
* [CURLOPT_COOKIEJAR](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEJAR.html) in the libcURL documentation.
* [CURLOPT_COOKIEFILE](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEFILE.html) in the libcURL documentation.