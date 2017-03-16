# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).CookieJar

## Property Declaration
```vbnet
 Dim CookieJar As FolderItem
```

## Remarks
Gets and sets the local file to be used as cookie storage (and enables the cookie engine if necessary.) If the file already exists then libcURL will read the cookies within and use them in subsequent transfers. Cookies are _not_ read from the file when you set this property. Rather, they will be read at the beginning of the next transfer attempt. 

New or altered cookies will be written back to the file when the [Flush](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Flush) method is called and after the EasyHandle is [destroyed](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Destructor); if the file does not exist it will be created.

Set this property to `Nil` to discontinue using a file.



## See also
* [CookieEngine.Enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Enabled)
* [CURLOPT_COOKIEJAR](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEJAR.html) in the libcURL documentation.
* [CURLOPT_COOKIEFILE](http://curl.haxx.se/libcurl/c/CURLOPT_COOKIEFILE.html) in the libcURL documentation.