# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).Destructor

## Method Signatures
```realbasic
 Private Sub Destructor()
```

## Remarks
Each unique `GlobalInitFlags` passed to the Constructor is reference counted. The `Destructor` decrements the reference count and, if the reference count reaches zero, calls `curl_global_cleanup`. 

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Constructor)
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Flags](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Flags)