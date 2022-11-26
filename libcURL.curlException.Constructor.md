# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curlException](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curlException).Constructor

## Method Signature
```realbasic
 Sub Constructor(ErrantItem As cURLHandle)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|ErrantItem|[cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle)|Any subclass of `cURLHandle`.|

## Remarks
Constructs a cURLException for the `ErrantItem`. If the `ErrantItem` is an instance of `EasyHandle` and [EasyHandle.UseErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer) is `True` then the exception message will include the contents of the [error buffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer).