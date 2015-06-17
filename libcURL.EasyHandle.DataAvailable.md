#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataAvailable

##Event Signature
```vbnet
 Event Function DataAvailable(NewData As String) As Integer
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|String|The data that is available.|

##Return value
The number of bytes successfully consumed which should be equal to the number of bytes provided. You may also return `CURL_WRITEFUNC_PAUSE` to consume _no_ data and pause the download.

##Notes
This event handles the [CURLOPT_WRITEFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_WRITEFUNCTION.html) callback. It is raised by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback). The new data is _discarded_ once this event returns. 

You must return the number of bytes that were successfully handled; if the number of bytes handled is different from the number of bytes provided then libcURL will assume that an error has occurred.

##A neat trick

On Linux and Mac OS X, you may optionally replace this callback with a file pointer which libcURL will automatically write downloaded data to. For example:
```vbnet
Function DownloadToFile(URL As String, ToFile As FolderItem) As Boolean
  #If TargetWin32 Then
    Return False
  #endif
  Dim curl As New libcURL.EasyHandle
  Dim filestream As BinaryStream = BinaryStream.Create(ToFile)
  Dim fstream As Integer = filestream.Handle(BinaryStream.HandleTypeFilePointer)
  If Not curl.SetOption(libcURL.Opts.WRITEDATA, fstream) Then Break
  If Not curl.SetOption(libcURL.Opts.WRITEFUNCTION, Nil) Then Break
  If Not curl.Perform(URL) Then MsgBox(libcURL.FormatError(curl.LastError))
  filestream.Close
  Return True
End Function

```
Attempting to do this under Win32 will cause libcURL to crash hard.

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[_curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle._curlWrite)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLIOCallback)
