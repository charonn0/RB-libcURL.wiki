# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).ResponseHeaders

## Property declaration
```xojo
 Dim ResponseHeaders As libcURL.ResponseHeaderEngine
```

## Remarks
Returns a reference to a [ResponseHeaderEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ResponseHeaderEngine) instance.

## Syntax example
```xojo
  Dim curl As New cURLClient
  If curl.Get("https://www.example.com/") Then
    Dim header As libcURL.ResponseHeader = curl.ResponseHeaders.GetHeader("Content-Type")
    MsgBox(header.Name + ": " + header.Value)
  End If
```