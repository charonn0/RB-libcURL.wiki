# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Default_CA_File

## Method Signature
```realbasic
 Protected Function Default_CA_File() As FolderItem
```

## Return value
A FolderItem referencing a file in the user's temporary files folder which contains a default list of trusted certificate authorities. This file will be automatically deleted when (and if) the application quits gracefully.

## Remarks
The returned file contains the default CA list for Mozilla products. Pass the FolderItem to an EasyHandle to use the CA list for all connections made through the EasyHandle. 

To generate an updated Mozilla CA file use one of these two scripts:
* [VBScript](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.vbs)
* [perl](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.pl)

## License
The default CA file is subject to the terms of the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/)

## Example
```realbasic
 Dim curl As New libcURL.EasyHandle
 curl.CA_ListFile = libcURL.Default_CA_File
```

## See also:
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile)
