## Synchronous
This example synchronously performs an HTTP HEAD request. 

```realbasic
  Dim curl As New cURLClient
  Dim headers As InternetHeaders
  If curl.Head("http://www.example.com/") Then
    headers = curl.ResponseHeaders
  End If
```

## Asynchronous
This example asynchronously performs an HTTP HEAD request. 
```realbasic
  Dim curl As New cURLClient
  curl.Head("http://www.google.com/")
  Dim headers As InternetHeaders
  Do
    App.DoEvents() ' async transfers require an event loop!
  Loop Until curl.IsTransferComplete
  headers = curl.ResponseHeaders
```

## See also
* [ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine) class