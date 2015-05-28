This example synchronously performs an HTTP HEAD request. 

```vbnet
  Dim curl As New cURLClient
  Dim headers As InternetHeaders
  If curl.Head("http://www.example.com/") Then
    headers = curl.GetResponseHeaders
  End If
```