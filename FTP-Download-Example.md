## Single file

This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) FTP download on the calling thread.

```vbnet
Dim c As New cURLClient
c.Username = "username"
c.Password = "seekrit"
Dim outputfile As FolderItem = SpecialFolder.Desktop.Child("file.zip")
Dim outputstream As BinaryStream = BinaryStream.Create(outputfile)
If Not c.Get("ftp://ftp.example.com/bin/file.zip", outputstream) Then
  MsgBox(libcURL.FormatError(c.LastError))
End If
outputstream.Close()
```

## Multiple files using wildcards

This example uses the [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard) class to download all zip files in the remote directory:

```vbnet
  Dim outputdir As FolderItem = SelectFolder()
  Dim w As New libcURL.Protocols.FTPWildCard
  w.LocalRoot = outputdir

  Dim c As New cURLClient(w) ' pass the FTPWildCard to cURLManager.Constructor(EasyHandle)
  c.Username = "username"
  c.Password = "seekrit"
  If Not c.Get("ftp://ftp.example.com/bin/*.zip") Then ' use a pattern in the URL
     MsgBox(libcURL.FormatError(c.LastError))
  End If
  outputdir.Launch
```