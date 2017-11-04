# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).Constructor

## Method Signature
```vbnet
 Protected Sub Constructor(GlobalInitFlags As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|GlobalInitFlags|Integer|A `CURL_GLOBAL_*` constant. Use `CURL_GLOBAL_DEFAULT` unless you know that you need a different value.|

## Remarks
Subclasses MUST call this Constructor in order to initialize libcURL: libcURL cannot be used before it has been initialized.

If libcURL has not yet been initialized with `GlobalInitFlags`, then libcURL is initialized with `GlobalInitFlags`. Otherwise nothing is initialized. In both cases the reference count for `GlobalInitFlags` is incremented.

If libcURL is not [available](https://github.com/charonn0/RB-libcURL/wiki/libcURL.IsAvailable) at runtime, a `PlatformNotSupportedException` will be raised.

## See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Destructor)
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Flags](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Flags)