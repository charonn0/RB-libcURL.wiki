# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).EnumSSLBackends

## Method Signature
```realbasic
 Protected Function EnumSSLBackends() As libcURL.SSLBackEnd()
```

## Return value
An array of available SSLBackEnds.

## Remarks
This method is only available in libcURL 7.56.0 and newer. Older versions will return an empty array.

This method can only be called before libcurl is initialized; consequently you **must not** call any other libcURL methods (besides `SetSSLBackend`) before using this method. This includes methods for checking the version number ([libcURL.Version.IsAtLeast](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsAtLeast) or [libcURL.Version.IsExactly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Version.IsExactly)). 

If libcURL was already initialized when this method is called then an exception will be raised.

## See also:
* [libcURL.SetSSLBackend](https://github.com/charonn0/RB-libcURL/wiki/libcURL.SetSSLBackend) 
* [libcURL.SSLBackEnd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.SSLBackEnd)
