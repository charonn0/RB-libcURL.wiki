#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).Close

##Method Signature
```vbnet
 Sub Close()
```
##Notes
Removes all remaining EasyHandles from the multi stack but does not destroy the stack. Calling this method will not automatically Close the individual EasyHandles in the stack unless removing the item removes the last reference to the EasyHandle, in which case the EasyHandle is automatically closed by its Destructor.

Under no circumstances should `Close` be called from `EasyHandle` or `MultiHandle` events. Doing so will raise an **IllegalLockingException**.