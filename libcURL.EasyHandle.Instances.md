# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Instances

## Property Declaration
```realbasic
 Private Shared Instances As Dictionary
```

## Remarks
Stores [WeakRefs](https://documentation.xojo.com/api/language/weakref.html) to instances of `EasyHandle`, keyed to their handle value. Callback functions use this [`Dictionary`](https://documentation.xojo.com/api/language/dictionary.html) to locate the instance on which to raise callback events. 

## See also
* [EasyHandle.InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitCallbacks)
* [EasyHandle.Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)