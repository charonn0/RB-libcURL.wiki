# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).EasyHandle

##Class Declaration
```vbnet
 Protected Class EasyHandle
 Inherits libcURL.cURLHandle
```

##Notes
This class implements the [curl_easy API](http://curl.haxx.se/libcurl/c/libcurl-easy.html).

Create a new instance, then use the SetOption method to define what cURL will be doing.

For example, setting the user-agent string:

```vbnet
Dim mcURL As New EasyHandle
If Not mcURL.SetOption(libcURL.Opts.USERAGENT, "RB-libcURL/1.0") Then
    MsgBox("cURL error: " + Str(mcURL.LastError))
End If
```

[SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption) accepts a Variant as the option value, but only certain types may be used. Setting an option value to an unsupported type will raise a TypeMismatchException.

**In order to receive downloaded data, you must handle (at least) the `DataAvailable` event.**

##Event Definitions
* [CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.CreateSocket)
* [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DataAvailable)
* [DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DataNeeded)
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DebugMessage)
* [Disconnected](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Disconnected)
* [HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.HeaderReceived)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Progess)
* [SeekStream](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SeekStream)
* [SSLInit](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SSLInit)

##Methods
* [Close](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Destructor)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.GetInfo)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.LastError)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Perform)
* [Read](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Read)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Resume)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOption)
* [SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SetOptionPtr)
* [Write](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Write)
* [_curlClose](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlClose)
* [_curlDebug](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlDebug)
* [_curlHeader](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlHeader)
* [_curlOpen](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlOpen)
* [_curlProgress](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlProgress)
* [_curlRead](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlRead)
* [_curlSSLInit](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlSSLInit)
* [_curlSeek](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlSeek)
* [_curlWrite](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlWrite)

##Properties
* [CA_ListFile As FolderItem](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.CA_ListFile)
* [LocalPort As Integer](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.LocalPort)
* [NetworkInterface As Integer](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.NetworkInterface)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Password)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Port)
* [RemoteIP As String](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.RemoteIP)
* [Timeout As Integer](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Timeout)
* [URL As String](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.URL)
* [UserAgent As String](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.UserAgent)
* [UserName As String](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.UserName)
* [Verbose As Boolean](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Verbose)

##Shared Properties
* [Instances As Dictionary](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.Instances)

##Shared Methods
* [CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.CloseCallback)
* [DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.DebugCallback)
* [HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.HeaderCallback)
* [InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.InitCallbacks)
* [ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.ReadCallback)
* [SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SSLInitCallback)
* [SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.SeekCallback)
* [WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle.WriteCallback)

##Delegate Methods
* [cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlIOCallback)
* [cURLCloseCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlCloseCallback)
* [cURLDebugCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlDebugCallback)
* [cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlOpenCallback)
* [cURLProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlProgressCallback)
* [cURLSSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/EasyHandle._curlSSLInitCallback)