# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).InitCallbacks

## Method Signature
```vbnet
 Protected Sub InitCallbacks()
```

## Remarks
Sets up default callback methods for the EasyHandle. If a subclass overrides this method then the override method will be called automatically from `EasyHandle.Constructor`. Override methods therefore MUST call `Super.InitCallbacks` to properly initialize all callbacks.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset)