# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Close

## Method Signature
```realbasic
 Sub Close()
```
## Remarks
Removes all remaining `EasyHandles` from the `MultiHandle` but does not destroy the `MultiHandle`. You may add more `EasyHandles` after calling this method to continue using the `MultiHandle`.

Calling this method does not destroy the individual `EasyHandles` either. They may be reused as well.