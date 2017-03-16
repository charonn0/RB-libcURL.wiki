# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Instances

## Property Declaration
```vbnet
 Private Shared Instances As Dictionary
```

## Remarks
Stores [WeakRefs](http://docs.xojo.com/index.php/WeakRef) to instances of `EasyHandle`, keyed to their handle value. Callback functions use this [`Dictionary`](http://docs.xojo.com/index.php/Dictionary) to locate the instance on which to raise callback events. 

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitCallbacks)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)