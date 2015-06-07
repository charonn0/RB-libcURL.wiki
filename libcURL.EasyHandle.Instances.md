#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Instances

##Property Declaration
```vbnet
 Private Shared Instances As Dictionary
```

##Notes
Stores [WeakRefs](http://docs.xojo.com/index.php/WeakRef) to instances of EasyHandle, keyed to their handle value. Callback functions use this Dictionary to locate the instance on which to raise callback events. 

##See also
* [EasyHandle.InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitCallbacks)
* [EasyHandle.Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)
* [EasyHandle.Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Close)