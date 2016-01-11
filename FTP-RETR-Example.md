##Single file

This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) FTP RETR request on the calling thread.

```vbnet
Dim curl As New cURLClient
If curl.Get("ftp://UserName:Password@ftp.example.com/bin/file.zip") Then
  Dim filedata As String = curl.GetDownloadedData()
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```

##Wildcard-matching multi-download

This example uses the [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/Protocol-Specific:-FTPWildCard) class to download all zip files in the remote directory:

```vbnet
  Dim outputdir As FolderItem = SelectFolder()
  Dim w As New libcURL.Protocols.FTPWildCard
  w.LocalRoot = outputdir

  Dim c As New cURLClient(w) ' pass the FTPWildCard to cURLManager.Constructor(EasyHandle)

  If Not c.Get("ftp://UserName:Password@ftp.example.com/bin/*.zip") Then ' use a pattern in the URL
    MsgBox("Error: " + Str(c.LastError))
  Else
    MsgBox("Success!")
    outputdir.Launch
  End If
```