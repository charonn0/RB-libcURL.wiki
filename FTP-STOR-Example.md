This example performs a synchronous FTP STOR request on the calling thread.

```vbnet
Dim curl As New cURLClient
Dim file As FolderItem = GetOpenFolderItem("")
Dim uploadstream As BinaryStream = BinaryStream.Open(file)
Dim FTPURL As String = "ftp://FTPUserName:FTPPassword@ftp.example.com/bin/" + file.Name
If curl.Put(FTPURL, uploadstream) Then
    MsgBox("Upload complete.")
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```