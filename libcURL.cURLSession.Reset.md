# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).Reset

## Method Signature
```realbasic
 Sub Reset()
```

## Remarks
Resets the cURLSession to a pristine state. All options that were previously set will be cleared and returned to their default values. Existing connections, the Session ID cache, the DNS cache, cookies, and shares are not affected. 

It is not necessary to call this method between transfers. 

## See also
* [EasyHandle.Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset) method