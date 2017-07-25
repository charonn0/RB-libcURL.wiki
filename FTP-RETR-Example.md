## Single file

This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) FTP RETR request on the calling thread.

```vbnet
Dim c As New cURLClient
c.Username = "username"
c.Password = "seekrit"
If c.Get("ftp://ftp.example.com/bin/file.zip") Then
  Dim filedata As String = c.GetDownloadedData()
Else
  MsgBox(libcURL.FormatError(c.LastError))
End If
```

## Wildcard-matching multi-download

This example uses the [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard) class to download all zip files in the remote directory:

```vbnet
  Dim outputdir As FolderItem = SelectFolder()
  Dim w As New libcURL.Protocols.FTPWildCard
  w.LocalRoot = outputdir

  Dim c As New cURLClient(w) ' pass the FTPWildCard to cURLManager.Constructor(EasyHandle)
  c.Username = "username"
  c.Password = "seekrit"
  If Not c.Get("ftp://ftp.example.com/bin/*.zip") Then ' use a pattern in the URL
    MsgBox("Error: " + Str(c.LastError))
  Else
    MsgBox("Success!")
    outputdir.Launch
  End If
```