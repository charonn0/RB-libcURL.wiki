This example deletes a file from a FTP server.

```vbnet
  Dim Server As String = "ftp://ftp.example.com/directory/subdirectory/"
  Dim RemoteFile As String = "file.bin"
  Dim curl As New cURLClient
  Dim cmds As New libcURL.curl_slist
  Call cmds.Append("DELE " + RemoteFile)
  Call curl.SetOption(libcURL.Opts.POSTQUOTE, cmds)
  Call curl.SetOption(libcURL.Opts.NOBODY, True)
  If Not curl.Get(Server) Then // GET a directory = FTP LIST
    MsgBox(libcURL.FormatError(curl.LastError))
  End If
```