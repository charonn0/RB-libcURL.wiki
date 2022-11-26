# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).CA_ListFile

## Property Declaration
```realbasic
 Dim CA_ListFile As FolderItem
```

## Remarks
Gets and sets the PEM file (or a directory of PEM files) containing one or more certificate authorities libcURL should trust to verify the proxy's SSL certificate.

Set this to [`libcURL.Default_CA_File`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Default_CA_File) to use the default CA list for Mozilla products. Set this to `Nil` to unset the current file/folder.

## See also
* [ProxyEngine.Secure](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Secure)
* [CURLOPT_PROXY_CAINFO](https://curl.se/libcurl/c/CURLOPT_PROXY_CAINFO.html) in the libcURL documentation.
* [CURLOPT_PROXY_CAPATH](https://curl.se/libcurl/c/CURLOPT_PROXY_CAPATH.html) in the libcURL documentation.

