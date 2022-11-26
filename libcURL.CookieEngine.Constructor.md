# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Constructor

## Method Signature
```realbasic
 Protected Sub Constructor(Owner As libcURL.EasyHandle)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Owner|EasyHandle|The EasyHandle whose cookies are to be manipulated|

## Remarks
Generally, you should not construct instances of this class. Use the value returned from [EasyHandle.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CookieEngine) (or [cURLClient.Cookies](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Cookies)) instead.