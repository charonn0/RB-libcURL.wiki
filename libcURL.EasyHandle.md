# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).EasyHandle

## Class Declaration
```realbasic
 Protected Class EasyHandle
 Inherits libcURL.cURLHandle
```

## Remarks
This class wraps the [curl_easy API](http://curl.haxx.se/libcurl/c/libcurl-easy.html). The "easy" moniker is more ironic than descriptive; for most transfers you probably want to use the [`cURLClient`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient) class to manage the `EasyHandle` for you. You can implement protocol-specific subclasses of `EasyHandle` and still use the cURLClient class to manage them (e.g. the [`FTPWildCard`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard) class.)

An instance of `EasyHandle` is a self-contained "session". It maintains its own caches, options, connections, cookies, etc., and can operate on one URL at a time. To share SSL session data, DNS caches, connection pools, and/or HTTP cookies among several instances of `EasyHandle` refer to the [`ShareHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle) class; to share connections refer to the [`MultiHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class.

### Basic use
Create a new instance, then use the [`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method to define what cURL will be doing.

For example, this snippet enables [automatic gzip decompression of HTTP](http://curl.haxx.se/libcurl/c/CURLOPT_ACCEPT_ENCODING.html):

```realbasic
Dim cURL As New libcURL.EasyHandle
If Not cURL.SetOption(libcURL.Opts.ACCEPT_ENCODING, "gzip") Then
    MsgBox("cURL error: " + Str(cURL.LastError))
End If
```

`SetOption` accepts a Variant as the option value, but only certain types may be used. Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Once all desired options have been set the transfer is ready to begin. The `EasyHandle` class provides a [`Perform`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform) method which will perform the transfer, however this method is ["hard" synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) and is not terribly useful outside of single-threaded console applications. You will almost always want to use the [`MultiHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class to perform the transfer, or use the cURLClient class which will do it for you.

During a transfer, libcURL will communicate through the `EasyHandle` by invoking its callback methods. These shared methods invoke their associated events on the appropriate instance of `EasyHandle`. Refer to the documentation on each event for further details.

The `DownloadStream` and/or `UploadStream` properties supersede the `DataAvailable` and/or `DataNeeded` events, respectively. If you define a stream you **must** remember to set it back to `Nil` (or overwrite with a new stream reference) when the stream is closed.

## Example
This example synchronously downloads a URL directly into a file on the user's desktop: 

```realbasic
  Dim c As New libcURL.EasyHandle
  Dim f As FolderItem = SpecialFolder.Desktop.Child("index.html")
  Dim bs As BinaryStream = BinaryStream.Create(f, True)
  c.DownloadStream = bs
  If Not c.Perform("http://www.example.com/index.html") Then MsgBox(libcURL.FormatError(c.LastError))
  bs.Close
  c.DownloadStream = Nil ' always set to nil when complete
```

## Event Definitions
* [DataAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataAvailable)
* [DataNeeded](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DataNeeded)
* [DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugMessage)
* [HeaderReceived](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderReceived)
* [Progress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Progess)
* [RequestInitiated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.RequestInitiated)
* [SeekStream](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekStream)

## Methods
* [ClearFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ClearFormData)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Constructor)
* [ErrorBuffer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ErrorBuffer)
* [GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetAuthMethods)
* [GetInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetInfo)
* [GetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetOption)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [KeepAlive](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.KeepAlive)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Operator_Compare)
* [Pause](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Pause)
* [Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Perform)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Reset)
* [Resume](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Resume)
* [SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetAuthMethods)
* [SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)
* [SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOptionPtr)
* [SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader)

## Properties
* [AutoDisconnect As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoDisconnect)
* [AutoReferer As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.AutoReferer)
* [BufferSize As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.BufferSize)
* [BufferSizeUpload As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.BufferSizeUpload)
* [CA_List As MemoryBlock](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_List)
* [CA_ListFile As FolderItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CA_ListFile)
* [ConnectionTimeout As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionTimeout)
* [ConnectionType As libcURL.ConnectionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ConnectionType)
* [CookieEngine As libcURL.CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CookieEngine)
* [CWDMethod As libcURL.CWDMethod](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CWDMethod)
* [DownloadStream As Writeable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DownloadStream)
* [FailOnServerError As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FailOnServerError)
* [FollowRedirects As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.FollowRedirects)
* [HTTPCompression As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HTTPCompression)
* [HTTPPreserveMethod As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HTTPPreserveMethod)
* [HTTPVersion As libcURL.HTTPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HTTPVersion)
* [IPVersion As libcURL.IPVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.IPVersion)
* [LocalPort As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.LocalPort)
* [MaxRedirects As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.MaxRedirects)
* [NetworkInterface As NetworkInterface](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.NetworkInterface)
* [PipeWait As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.PipeWait)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Password)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Port)
* [ProxyEngine As libcURL.ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProxyEngine)
* [RemoteIP As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.RemoteIP)
* [RequestHeaderEngine As libcURL.RequestHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.RequestHeaderEngine)
* [ResponseHeaderEngine As libcURL.ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ResponseHeaderEngine)
* [Secure As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Secure)
* [SSLVersion As libcURL.SSLVersion](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SSLVersion)
* [Timeout As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Timeout)
* [UploadLength As Int64](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadLength)
* [UploadMode As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadMode)
* [UploadStream As Readable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UploadStream)
* [URL As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.URL)
* [UseErrorBuffer As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseErrorBuffer)
* [UseProgressEvent As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UseProgressEvent)
* [UserAgent As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UserAgent)
* [UserName As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.UserName)
* [Verbose As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose)

## See also
* [FTPWildCard](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Protocols.FTPWildCard)

***

# Internal API
The following methods and properties are internal to the EasyHandle and its subclasses. You don't need to worry about these unless you're modifying or subclassing the EasyHandle class.

## Methods
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Destructor)
* [InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitCallbacks)
* [curlDebug](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlDebug)
* [curlHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlHeader)
* [curlInitRequest](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlInitRequest)
* [curlProgress](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgress)
* [curlRead](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlRead)
* [curlSeek](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlSeek)
* [curlWrite](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlWrite)

## Shared Properties
* [Instances As Dictionary](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances)

## Shared Methods
* [CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback)
* [DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugCallback)
* [HeaderCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.HeaderCallback)
* [InitRequestCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.InitRequestCallback)
* [ReadCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ReadCallback)
* [SeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SeekCallback)
* [WriteCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.WriteCallback)

## Delegate Methods
These delegate types cannot be instantiated directly. Rather, these are used to differentiate among, and enforce type safety for, anonymous delegates passed into the `SetOption` method. `SetOption` will automatically marshal delegates matching these signatures and reject all others. You aren't expected to understand this unless you're overriding the default callback methods.
* [cURLDebugCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlDebugCallback)
* [cURLInitRequestCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLInitRequestCallback)
* [cURLIOCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlIOCallback)
* [cURLProgressCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlProgressCallback)
* [cURLSeekCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.cURLSeekCallback)
