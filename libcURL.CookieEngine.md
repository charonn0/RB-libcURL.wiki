# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).CookieEngine

##Class Declaration
```vbnet
 Public Class CookieEngine
```

##Remarks
This class presents an interface to libcURL's cookie management subsystem (the "cookie engine"). Each instance of [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) has its own cookie engine. To share cookies among several EasyHandles, refer to the [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle) class.

The cookie engine works much like that in a web browser: automatically collecting cookies when they are received, inserting them into subsequent requests when appropriate, and deleting them when they [expire](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Expiry) or a [new session](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.NewSession) is begun. The cookie engine indexes cookies by name and domain. Cookies are only sent if the remote host matches the domain. 

You may add/update cookies by calling the [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.SetCookie) method. Existing cookies with the same name and domain are overwritten.

You should always specify a domain name when setting cookies, especially if you are connecting to multiple domains. Cookies without a domain (`""`) will be sent to **all** hosts, will **not** be updated if a remote host uses the `Set-Cookie:` header, and will be sent **in addition** to any same-named cookies which do specify a domain.

Cookies may have an explicit expiration date; those without one expire at the end of the session. Expired cookies are discarded by the cookie engine; to delete a specific cookie you may [change it's expiration date](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Expiry) to a point in the past (Note: 1/1/1970 00:00:00 GMT is the earliest valid expiration date.)

The cookie engine can optionally load and store cookies in a text file (Netscape cookiejar format). 

###Domain name matching
Handling cookies correctly means understanding how libcurl decides to send a particular cookie to a given server. Each cookie is associated with a domain name. This domain name might be fully-qualified (e.g. `www.example.com` or it might omit some or all subdomains (e.g. `.example.com` or `example.com`). A cookie is sent if its domain "tail" matches the server's domain, for example the server at `www.example.com` would receive cookies for `.example.com` but not `api.example.com`.

This table lists the result of several example comparisons:

||`example.com`|`www.example.com`|`api.example.com`|`www.example.net`|
|---|---|---|---|---|---|
|`example.com`|True|True|True|False|
|`www.example.com`|True|True|False|False|
|`api.example.com`|True|False|True|False|
|`www.example.net`|False|False|False|True|

`example.com` is equivalent to `.example.com` for the purposes of comparison.


##Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Count)
* [DeleteAll](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.DeleteAll)
* [DeleteSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.DeleteSession)
* [Domain](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Domain)
* [Expiry](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Expiry)
* [Flush](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Flush)
* [HTTPOnly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.HTTPOnly)
* [Invalidate](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Invalidate)
* [Lookup](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Lookup)
* [Name](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Name)
* [NewSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.NewSession)
* [Path](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Path)
* [Reload](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Reload)
* [SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.SetCookie)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.StringValue)
* [Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Value)

##Properties
* [CookieJar](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.CookieJar)
* [Enabled](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.Enabled)

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CookieEngine)
* [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetCookie).[SetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetCookie)
* [cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.SetCookie).[GetCookie](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.GetCookie)
* [HTTP Cookie specification](http://curl.haxx.se/rfc/cookie_spec.html) in the libcURL documentation.