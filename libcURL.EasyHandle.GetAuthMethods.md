# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).GetAuthMethods

## Method Signature
```realbasic
 Function GetAuthMethods() As libcURL.HTTPAuthMethods
```

## Return value
An [HTTPAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods) object which represents the available/enabled HTTP authentication methods (Basic, Digest, etc.)

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetAuthMethods)
* [CURLINFO_HTTPAUTH_AVAIL](http://curl.haxx.se/libcurl/c/CURLINFO_HTTPAUTH_AVAIL.html) in the libcURL documentation.
