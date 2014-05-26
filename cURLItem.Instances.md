#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Instances

##Property Declaration
```vbnet
 Private Shared Instances As Dictionary
```

##Notes
Stores [WeakRefs](http://docs.xojo.com/index.php/WeakRef) to instances of cURLItem, keyed to their handle value. Callback functions use this Dictionary to locate the instance on which to raise callback events. 

##See also
* [cURLItem.InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.InitCallbacks)
* [cURLItem.Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Constructor)
* [cURLItem.Close](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Close)