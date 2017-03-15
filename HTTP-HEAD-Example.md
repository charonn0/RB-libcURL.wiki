## Synchronous
This example [_synchronously_](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) performs an HTTP HEAD request. 

```vbnet
  Dim curl As New cURLClient
  Dim headers As InternetHeaders
  If curl.Head("http://www.example.com/") Then
    headers = curl.GetResponseHeaders
  End If
```

## Asynchronous
This example asynchronously performs an HTTP HEAD request. 
```vbnet
  Dim curl As New cURLClient
  curl.Head("http://www.google.com/")
  Dim headers As InternetHeaders
  Do
    App.DoEvents() ' async transfers require an event loop!
  Loop Until curl.IsTransferComplete
  headers = curl.GetResponseHeaders
```