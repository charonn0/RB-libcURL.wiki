#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).Close

##Method Signature
```vbnet
 Sub Close()
```
##Notes
Removes all remaining cURLItems and cleans up the multi stack. Calling this method will not automatically Close the individual cURLItems in the stack unless removing the item removes the last reference to the cURLItem, in which case the cURLItem is automatically closed by its Destructor.