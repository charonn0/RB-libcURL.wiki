#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLManager](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager).Reset

##Method Signature
```vbnet
 Sub Reset()
```

##Remarks
Resets the cURLManager to a pristine state. All options that were previously set will be cleared and returned to their default values. Existing connections, the Session ID cache, the DNS cache, cookies, and shares are not affected. 

It is not necessary to call this method between transfers. 

To return the EasyHandle to basic retrieval semantics without resetting all other options you may call the [EasyHandle.ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData) method instead.

##See also
* [EasyHandle.Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData) method