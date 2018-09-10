# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL).AnyScheme
## Property Declaration
```vbnet
 Dim AnyScheme As Boolean = True
```

## Remarks
If `False`, the URL parser will fail on schemes corresponding to unknown or unavailable protocols.

The default is `True`, which means the parser will accept any legally-formatted scheme.

## See also
* [CURLU_NON_SUPPORT_SCHEME](https://curl.haxx.se/libcurl/c/curl_url_set.html#CURLUNONSUPPORTSCHEME) in the libcURL documentation