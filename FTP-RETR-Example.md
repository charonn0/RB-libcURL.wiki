This example performs a synchronous FTP RETR request on the calling thread.

```vbnet
Dim curl As New cURLClient
If curl.Get("ftp://UserName:Password@ftp.example.com/bin/file.zip") Then
  Dim filedata As String = curl.GetDownloadedData()
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```