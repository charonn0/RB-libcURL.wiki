# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).NewSession

## Method Signature
```realbasic
 Function NewSession() As Boolean
```

## Return value
Returns `True` if the operation succeeded.

## Remarks
Deletes all in-memory session cookies and prevents libcURL from loading session cookies from a file. A "session cookie" is any cookie without an explicit expiration date

## See also
* [CURLOPT_COOKIESESSION](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIESESSION.html) in the libcURL documentation.
* [CURLOPT_COOKIELIST](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIELIST.html) in the libcURL documentation.