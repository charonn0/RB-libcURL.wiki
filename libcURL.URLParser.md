# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URLParser

## Class Declaration
```realbasic
 Protected Class URLParser
 Inherits libcURL.cURLHandle
```

## Remarks
**Note**: This class is only available when using libcurl 7.62.0 or later.

This class provides access to libcurl's URL parser. 

## Example
```realbasic
  Dim u As New libcURL.URLParser("http://www.example.net/")
  u.Hostname = "www.example.com"
  u.Scheme = "https"
  u.Path = "/foo/bar.bin"
  u.Arguments = "arg1=1&arg2=2"
  u.AppendArgument("arg3", "3")
  u.Fragment = "top"
  MsgBox(u.StringValue) ' https://www.example.com/foo/bar.bin?arg1=1&arg2=2&arg3=3#top
```

## Methods
* [AppendArgument](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.AppendArgument)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Constructor)
* [GetPartContent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.GetPartContent)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Operator_Compare)
* [SetPartContent](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.SetPartContent)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.StringValue)

## Properties
* [AnyScheme As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.AnyScheme)
* [Arguments As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Arguments)
* [Filename As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Filename)
* [Fragment As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Fragment)
* [Hostname As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Hostname)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Password)
* [Path As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Path)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Port)
* [Scheme As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Scheme)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.Username)

## Shared Methods
* [IsAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URLParser.IsAvailable)


## See also
* [`curl_url`](https://curl.haxx.se/libcurl/c/curl_url.html) in the libcURL documentation.