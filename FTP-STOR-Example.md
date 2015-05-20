This example performs a synchronous FTP STOR request on the calling thread.

```vbnet
Dim curl As New cURLClient
Dim file As FolderItem = GetOpenFolderItem("")
Dim uploadstream As BinaryStream = BinaryStream.Open(file)
If curl.Put("ftp://FTPUserName:FTPPassword@ftp.example.com/bin/" + file.Name, uploadstream) Then
    MsgBox("Upload complete.")
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```