work in progress.

libcURL implements an optional cookie management system (the "Cookie Engine") which works much like that in a web browser: automatically collecting cookies when they are received and then sending them back when appropriate. The CookieEngine class is the primary means of managing cookies collected by libcURL; you will almost never have cause to manually set cookie headers.

##Caveat
Cookies are updated after a transfer. This means that any cookies you set yourself will not appear in the CookieEngine list until a transfer has occurred, regardless of whether the cookies in question are used in the transfer.

##
This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) HTTP GET request on the calling thread.

```vbnet
Dim curl As New cURLClient
If curl.Get("http://www.example.com/") Then
  Dim page As String = curl.GetDownloadedData()
Else
  MsgBox(libcURL.FormatError(curl.LastError))
End If
```
##Asychronous
This example performs an asynchronous HTTP GET in a console application, and prints the output directly to the screen. The `Get` method accepts an optional `Writeable` object to which downloaded data should be written. Because this is a console application an event loop must be supplied for the asynchronous transfers to run on:

```vbnet
  Dim curl As New cURLClient
  curl.Get("http://www.example.com/", stdout) ' stdout implements Writeable
  Do
    App.DoEvents() ' async transfers require an event loop!
  Loop Until curl.IsTransferComplete

  If curl.GetStatusCode <> 200 Then 
    Print("HTTP Status: " + Str(curl.GetStatusCode))
  End If
```

