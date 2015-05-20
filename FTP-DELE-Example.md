This example deletes a file from a FTP server.

```vbnet
Function FTPDelete(FTPDirectoryURL As String, FileName As String) As Integer
  Dim curl As New cURLClient
  Dim cmds As New libcURL.curl_slist
  Call cmds.Append("DELE " + FileName)
  If Not curl.SetOption(libcURL.Opts.POSTQUOTE, cmds) Then Return curl.LastError
  If Not curl.SetOption(libcURL.Opts.NOBODY, True) Then Return curl.LastError
  If Not curl.Get(FTPDirectoryURL) Then Return curl.LastError
End Function
