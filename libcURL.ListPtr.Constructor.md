#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Constructor

##Method Signature
```vbnet
 Sub Constructor(ListPtr As Ptr = Nil, GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|ListPtr|`Ptr`|Optional. If specified, a pointer to the first element in an existing list.|
|GlobalInitFlags|Integer|Optional. A `CURL_GLOBAL*` constant with which to initialize libcURL.|

##Remarks
If `ListPtr` is not specified or is `Nil`, creates a new list. Otherwise the pointer address will be copied.

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised
