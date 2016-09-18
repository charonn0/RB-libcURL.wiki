#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Protocols](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols).FTPWildCard


##Class Declaration
```vbnet
 Class FTPWildCard
 Inherits libcURL.EasyHandle
```

##Remarks
This class wraps libcURL's built-in FTP WildCard download feature. If libcURL understands the server's LIST response format, then you can use this class to enumerate or download all the files in a remote directory whose name matches a specific pattern. 

Since this class is a subclass of [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle), it can be used anywhere an EasyHandle is [expected](https://en.wikipedia.org/wiki/Liskov_substitution_principle). This means that you can use the [cURLClient](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient) class to conduct WildCard transfers:

```vbnet
  Dim outputdir As FolderItem = SelectFolder()
  Dim w As New libcURL.Protocols.FTPWildCard
  w.LocalRoot = outputdir

  Dim c As New cURLClient(w) ' pass the FTPWildCard to cURLManager.Constructor(EasyHandle)

  If Not c.Get("ftp://ftp.example.com/pub/*.htm*") Then ' use a pattern in the URL
    MsgBox("Error: " + Str(c.LastError))
  Else
    MsgBox("Success!")
    outputdir.Launch
  End If
```

See [this page](http://curl.haxx.se/libcurl/c/CURLOPT_WILDCARDMATCH.html#DESCRIPTION) for a description of supported patterns.

You may also implement custom pattern matching by setting `CustomMatch=True` and handling the `PatternMatch` event.

###Downloading to memory
You may avoid writing downloaded data to disk by setting the `LocalRoot` property (or the `LocalFile` parameter to the `QueueFile` event) to `Nil` and handling the `DataAvailable` event.

##Event Definitions
* [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable)
* [PatternMatch](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.PatternMatch)
* [QueueFile](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.QueueFile)

##Methods
* [ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)
* [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Resume)
* [SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)
* [SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOptionPtr)
* [SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader)

##Properties
* [CustomMatch As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.CustomMatch)
* [LocalRoot As FolderItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.LocalRoot)
* [OverwriteLocalFiles As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.OverwriteLocalFiles)
* [Remaining As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard.Remaining)
