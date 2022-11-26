# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).[FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard).LocalRoot

## Property Declaration
```realbasic
 Dim LocalRoot As FolderItem
```

## Remarks
If not `Nil`, libcURL will download files into the specified directory using their original names. Otherwise downloaded data will be passed to the [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable) event.

You can alter the download location of an individual file in the [QueueFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.QueueFile) event.
