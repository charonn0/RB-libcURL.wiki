# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).SetAuthMethods

## Method Signature
```realbasic
 Function SetAuthMethods(NewAuthMask As libcURL.HTTPAuthMethods) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|NewAuthMask|[HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods)|An object which represents the HTTP authentication methods which should be allowed|

## Return value
If the operation succeeds this method returns `True`.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetAuthMethods)
* [CURLOPT_HTTPAUTH](http://curl.haxx.se/libcurl/c/CURLOPT_HTTPAUTH.html) in the libcURL documentation.
