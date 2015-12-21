#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ClearFormData

##Method Signature
```vbnet
 Sub ClearFormData()
```

##Remarks
Removes any HTTP form which was previously set using [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData).

You can use this method as a "soft" version of the [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset) method. Calling this method, even if no form has been set, will return the EasyHandle's options to basic retrieval semantics.