# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).OverwriteLocalFiles

## Property Declaration
```realbasic
 Dim OverwriteLocalFiles As Boolean
```

## Remarks
If `True`, existing local files are automatically overwritten (c.f. [BinaryStream.Create](https://docs.xojo.com/index.php/BinaryStream.Create)). The default is `False`, in which case an existing local file will cause the transfer to fail with curl error code `CURLE_CHUNK_FAILED`(88).