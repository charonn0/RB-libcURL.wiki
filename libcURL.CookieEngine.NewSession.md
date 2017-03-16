# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).NewSession

## Method Signature
```vbnet
 Function NewSession() As Boolean
```

## Return value
Returns `True` if the operation succeeded.

## Remarks
Deletes all in-memory cookies which do not have an explicit expiration date and prevents libcURL from loading session cookies from a file.

## See also
* [CURLOPT_COOKIESESSION](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIESESSION.html) in the libcURL documentation.
* [CURLOPT_COOKIELIST](https://curl.haxx.se/libcurl/c/CURLOPT_COOKIELIST.html) in the libcURL documentation.