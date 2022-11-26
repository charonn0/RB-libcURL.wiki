# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).ClearFormData

## Method Signature
```realbasic
 Sub ClearFormData()
```

## Remarks
Removes any HTTP forms from the EasyHandle and returns the EasyHandle's options to basic retrieval semantics. You can use this method as a "soft" version of the [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset) method, even if no form has been set or a protocol other than HTTP is being used.