# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Close

## Method Signature
```vbnet
 Sub Close()
```

## Remarks
Explicitly closes all libcURL handles associated with the `cURLManager` instance. Automatically called by the `Destructor`.

To use an instance of `cURLManager` after calling this method you must assign a new instance of [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) to [cURLManager.EasyItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.EasyItem).