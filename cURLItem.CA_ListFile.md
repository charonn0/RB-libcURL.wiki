#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).CA_ListFile

##Property Declaration
```vbnet
 Dim CA_ListFile As FolderItem
```

##Notes
Gets and sets the PEM file containing one or more certificate authorities libcURL should trust to verify the peer with.

The included [DEFAULT_CA_INFO_PEM](https://github.com/charonn0/RB-libcURL/blob/master/DEFAULT_CA_INFO_PEM) file contains the default CA list for Mozilla products. To generate an updated Mozilla CA file use one of these two scripts:
* [VBScript](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.vbs)
* [Perl](https://github.com/bagder/curl/blob/master/lib/mk-ca-bundle.pl)