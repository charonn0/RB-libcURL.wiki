#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Default_CA_File

##Method Signature
```vbnet
 Protected Function Default_CA_File() As FolderItem
```

##Return value
Returns a FolderItem in the user's temporary files folder containing a list of certificate authorities.

##Notes
The returned file contains the default CA list for Mozilla products. Pass the FolderItem to a EasyHandle to use the CA list for all connections made through the EasyHandle. SSL/TLS will not work without a CA file set.

To generate an updated Mozilla CA file use one of these two scripts:
* [VBScript](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.vbs)
* [Perl](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.pl)

##See also:
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile)
