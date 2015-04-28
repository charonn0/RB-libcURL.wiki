#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Default_CA_File

##Method Signature
```vbnet
 Protected Function Default_CA_File() As FolderItem
```

##Return value
Returns a FolderItem in the user's temporary files folder containing a list of certificate authorities.

##Notes
Pass the returned FolderItem to a cURLItem to use the CA list for all connections made through the cURLItem. SSL/TLS will not work without a CA file set.

##See also:
* [cURLItem.CA_ListFile](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CA_ListFile)
