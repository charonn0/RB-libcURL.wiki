# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).CA_ListFile

## Property Declaration
```vbnet
 Dim CA_ListFile As FolderItem
```

## Remarks
Gets and sets the PEM file (or a directory of PEM files) containing one or more certificate authorities libcURL should trust to verify the peer's SSL certificate.

Set this to [`libcURL.Default_CA_File`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File) to use the default CA list for Mozilla products. Set this to `Nil` to unset the current file/folder.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType)
* [CURLOPT_CAINFO](http://curl.haxx.se/libcurl/c/CURLOPT_CAINFO.html) in the libcURL documentation.
* [CURLOPT_CAPATH](http://curl.haxx.se/libcurl/c/CURLOPT_CAPATH.html) in the libcURL documentation.

