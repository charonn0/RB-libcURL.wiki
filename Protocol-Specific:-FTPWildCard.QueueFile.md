#[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/Protocol-Specific:-FTPWildCard).QueueFile

##Event Signature
```vbnet
  Event Function QueueFile(RemoteName As String, ByRef LocalFile As FolderItem, IsDirectory As Boolean, UnixPerms As Permissions) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteName|String|The wildcard pattern used for the transfer.|
|LocalFile|FolderItem|Passed by reference, the proposed destination for the transfer.|
|IsDirectory|Boolean|If `True`, the file is actually a directory.|
|UnixPerms|Permissions|The Unix-style permissions for the file.|

#Return value
Return `True` to **skip** the file.

##Remarks
This event handles the [CURLOPT_CHUNK_BGN_FUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_CHUNK_BGN_FUNCTION.html) callback. It indicates that the file specified by the parameters is about to begin transferring.
