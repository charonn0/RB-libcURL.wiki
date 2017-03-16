# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).ExcludeHost

## Method Signature
```vbnet
 Function ExcludeHost(Hostname As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Hostname|String|A hostname which should be excluded from proxying|

## Return value
Returns `True` if the operation succeeded. 

## Remarks
Specify the hostname only; i.e. if the URL is `http://www.example.com/index.html` then `www.example.com` is the hostname.

## See also
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[IncludeHost](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.IncludeHost)

