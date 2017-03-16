# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).PatternMatch

## Event Signature
```vbnet
  Event Function PatternMatch(Pattern As String, Filename As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Pattern|String|The wildcard pattern used for the transfer.|
|Filename|String|The filename to match against `Pattern`.|

## Return value
Return `True` if the `Filename` matches the `Pattern`.

## Remarks
This event handles the [CURLOPT_FNMATCH_FUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_FNMATCH_FUNCTION.html) callback. 

This event is raised when [`CustomMatch=True`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.CustomMatch). It allows you to provide your own pattern-matching code. 

## See also
* [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).[CustomMatch](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.CustomMatch)