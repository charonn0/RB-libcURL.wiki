# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLItem

##Class Declaration
```vbnet
 Protected Class cURLItem
 Inherits libcURL.cURLHandle
```

##Notes
This class implements the [curl_easy API](http://curl.haxx.se/libcurl/c/libcurl-easy.html).

Create a new instance, then use the SetOption method to define what cURL will be doing.

For example, setting the user-agent string:

```vbnet
Dim mcURL As New cURLItem
If Not mcURL.SetOption(libcURL.Opts.USERAGENT, "RB-libcURL/1.0") Then
    MsgBox("cURL error: " + Str(mcURL.LastError))
End If
```

[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) accepts a Variant as the option value, but only certain types may be used. Setting an option value to an unsupported type will raise a TypeMismatchException.

**In order to receive downloaded data, you must handle (at least) the `DataAvailable` event.**

##Event Definitions
* [CreateSocket](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CreateSocket)
* [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataAvailable)
* [DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DataNeeded)
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugMessage)
* [Disconnected](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Disconnected)
* [HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderReceived)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Progess)
* [SeekStream](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekStream)
* [SSLInit](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInit)

##Methods
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Destructor)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.GetInfo)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLHandle.LastError)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Perform)
* [Read](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Read)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Resume)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)
* [Write](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Write)
* [_curlClose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlClose)
* [_curlDebug](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlDebug)
* [_curlHeader](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlHeader)
* [_curlOpen](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlOpen)
* [_curlProgress](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlProgress)
* [_curlRead](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlRead)
* [_curlSSLInit](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlSSLInit)
* [_curlSeek](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlSeek)
* [_curlWrite](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.curlWrite)

##Properties
* [CA_ListFile As FolderItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CA_ListFile)
* [LocalPort As Integer](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.LocalPort)
* [NetworkInterface As Integer](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.NetworkInterface)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Password)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Port)
* [RemoteIP As String](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.RemoteIP)
* [Timeout As Integer](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Timeout)
* [URL As String](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.URL)
* [UserAgent As String](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.UserAgent)
* [UserName As String](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.UserName)
* [Verbose As Boolean](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Verbose)

##Shared Properties
* [Instances As Dictionary](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances)

##Shared Methods
* [CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.CloseCallback)
* [DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugCallback)
* [HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.HeaderCallback)
* [InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.InitCallbacks)
* [ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.ReadCallback)
* [SSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SSLInitCallback)
* [SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SeekCallback)
* [WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.WriteCallback)

##Delegate Methods
* [cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLIOCallback)
* [cURLCloseCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCloseCallback)
* [cURLDebugCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLDebugCallback)
* [cURLOpenCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLOpenCallback)
* [cURLProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLProgressCallback)
* [cURLSSLInitCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLSSLInitCallback)