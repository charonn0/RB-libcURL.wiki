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

##Uploading a directory tree
This recursive function uploads a directory using FTP:
```vbnet
Function RecursiveFTPUpload(cURL As cURLClient, Directory As FolderItem, Server As String, RemoteDir As String = "/") As Integer
  Dim c As Integer = Directory.Count
  Dim err As Integer
  Call cURL.SetOption(libcURL.Opts.FTP_CREATE_MISSING_DIRS, True)  

  For i As Integer = 1 To c
    Dim item As FolderItem = Directory.Item(i)
    Dim RemoteName As String = Server + RemoteDir + item.Name
    
    If Not item.Directory Then
      Dim bs As BinaryStream = BinaryStream.Open(item)
      If Not cURL.Put(RemoteName, bs) Then err = cURL.LastError
      bs.Close
      
    Else
      If cURL.Get(Server + RemoteDir) Then ' create the directory
        err = RecursiveFTPUpload(cURL, item, Server, RemoteDir + item.Name + "/") ' Recurse into it
      Else
        err = cURL.LastError
      End If
    End If
    If err <> 0 Then Exit For
  Next
  
  Return err
End Function
```

Usage:
```vbnet
Dim c As New cURLClient
Dim root As FolderItem ' the directory to upload
Dim err As Integer = RecursiveFTPUpload(c, root, "ftp://user:pass@ftp.example.com", "/public_html/")
```