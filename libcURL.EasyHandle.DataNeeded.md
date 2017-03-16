# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DataNeeded

## Event Signature
```vbnet
 Event Function DataNeeded(Buffer As MemoryBlock, MaxLength As Integer) As Integer
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|A buffer into which uploaded data should be copied.|
|MaxLength|Integer|The **maximum** number of bytes requested.|

## Return value
The number of bytes **actually** copied, or `0` to indicate the end of the stream. You may also return `CURL_READFUNC_ABORT` or `CURL_READFUNC_PAUSE` to abort or pause the transfer, respectively. If you abort or pause the transfer then any data copied to the buffer will be ignored.

## Remarks
This event handles the [CURLOPT_READFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_READFUNCTION.html) callback if no [UploadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream) is specified. It is raised by [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback). This event means that the upload stream requires additional data.

Fill the `Buffer` with _no more_ than `MaxLength` bytes of data, and return the _actual_ number of bytes provided.

## A neat trick
On Linux and Mac OS X, you may optionally replace this callback with a file pointer which libcURL will automatically read uploaded data from. For example:
```vbnet
Function UploadFromFile(URL As String, SourceFile As FolderItem) As Boolean
  #If TargetWin32 Then
    Return False
  #endif
  
  Dim curl As New libcURL.EasyHandle
  Dim filestream As BinaryStream = BinaryStream.Open(SourceFile)
  Dim fstream As Integer = filestream.Handle(BinaryStream.HandleTypeFilePointer)
  Call curl.SetOption(libcURL.Opts.READDATA, fstream)
  Call curl.SetOption(libcURL.Opts.READFUNCTION, Nil)
  If Not curl.Perform(URL) Then MsgBox(libcURL.FormatError(curl.LastError))
  filestream.Close
  Return True
End Function
```
Attempting to do this under Win32 will cause libcURL to crash hard.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[UploadStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlRead](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlRead)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[cURLCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLCallback)