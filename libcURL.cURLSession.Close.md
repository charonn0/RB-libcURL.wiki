# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).Close

## Method Signature
```realbasic
 Sub Close()
```

## Remarks
Explicitly closes all libcURL handles associated with the `cURLSession` instance. Automatically called by the `Destructor`.

To use an instance of `cURLSession` after calling this method you must assign a new instance of [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) to [cURLSession.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.EasyHandle).