# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).CustomMatch

## Property Declaration
```realbasic
 Dim CustomMatch As Boolean
```

## Remarks
If `True`, libcURL will raise the [`PatternMatch`](https://github.com/charonn0/RB-libcURL/wiki/libcurl.Protocols.FTPWildCard.PatternMatch) event instead of using its own internal matching function. The default is `False`.

## See also
* [CURLOPT_FNMATCH_FUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_FNMATCH_FUNCTION.html) in the libcURL documentation