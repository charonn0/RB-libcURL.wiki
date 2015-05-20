This example performs a synchronous FTP STOR request on the calling thread.

```vbnet
Dim curl As New cURLClient
Dim file As FolderItem = GetOpenFolderItem("")
Dim upload As BinaryStream = BinaryStream.Open(file)
If curl.Put("ftp://UserName:Password@ftp.example.com/bin/" + file.Name, upload) Then
    MsgBox("Upload complete.")
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```