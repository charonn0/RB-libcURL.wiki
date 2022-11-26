# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CA_List

## Property Declaration
```realbasic
 Dim CA_List As MemoryBlock
```

## Remarks
Note: This feature was added in libcurl 7.77.0 and might not be available from all supported TLS backends.

Gets and sets the memoryblock containing one or more certificate authorities libcURL should trust to verify the peer with. Set this to `DEFAULT_CA_INFO_PEM` to use the default CA list for Mozilla products. Set this to `Nil` to unset the current list. [EasyHandle.Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure) must be set to `True` to enable certificate verification.

This property overrides the [EasyHandle.CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile) if both are set. 

## See also
* [EasyHandle.Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure)
* [EasyHandle.ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType)
* [CURLOPT_CAINFO_BLOB](https://curl.se/libcurl/c/CURLOPT_CAINFO_BLOB.html) in the libcURL documentation.

