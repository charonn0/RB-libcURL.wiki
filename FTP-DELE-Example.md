This example deletes a file from a FTP server.

```vbnet
  Dim Server As String = "ftp://ftp.example.com"
  Dim RemoteFile As String = "index.html"
  Dim RemoteDir As String = "/public_html/"
  Dim curl As New cURLClient
  Dim cmds As New libcURL.curl_slist
  Call cmds.Append("DELE " + RemoteFile)
  Call curl.SetOption(libcURL.Opts.POSTQUOTE, cmds)
  Call curl.SetOption(libcURL.Opts.NOBODY, True)
  If Not curl.Get(Server + RemoteDir) Then 
    MsgBox(libcURL.FormatError(curl.LastError))
  End If
```