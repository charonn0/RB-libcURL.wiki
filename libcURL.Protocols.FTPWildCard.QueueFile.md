#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).QueueFile

##Event Signature
```vbnet
  Event Function QueueFile(RemoteName As String, ByRef LocalFile As FolderItem, IsDirectory As Boolean, UnixPerms As Permissions) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|RemoteName|String|The name of the remote file which is about to be downloaded.|
|LocalFile|FolderItem|Passed by reference, the proposed destination for the download.|
|IsDirectory|Boolean|If `True`, the file is actually a directory.|
|UnixPerms|[Permissions](http://docs.xojo.com/index.php/Permissions)|The Unix-style permissions for the remote file, if available.|

##Return value
Return `True` to **skip** the file.

##Remarks
This event handles the [CURLOPT_CHUNK_BGN_FUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_CHUNK_BGN_FUNCTION.html) callback. It indicates that the file specified by the parameters is about to begin transferring.

The proposed destination is passed as the `LocalFile` parameter; you may override the destination by manipulating `LocalFile`. Setting `LocalFile` to `Nil` will cause the [`DataAvailable`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable) event to be raised instead of writing received data to a file.
