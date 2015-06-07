#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).Close

##Method Signature
```vbnet
 Sub Close() 
```
##Notes
Calls the overridden [MultiHandle.Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Close) method, then cleans up the share.

Called automatically by the superclass destructor. 