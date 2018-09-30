# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).URL

## Class Declaration
```vbnet
 Protected Class URL
 Inherits libcURL.cURLHandle
```

## Remarks
This class wraps the [curl_url API](https://curl.haxx.se/libcurl/c/curl_url.html). It represents a parsed URL.

Note: The curl_url API is experimental and only available from curl 7.62.0 onward.

## Methods
* [AppendArgument](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.AppendArgument)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Constructor)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Operator_Compare)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.StringValue)

## Properties
* [AnyScheme As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.AnyScheme)
* [Arguments As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Arguments)
* [Fragment As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Fragment)
* [Hostname As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Hostname)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Password)
* [Path As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Path)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Port)
* [Scheme As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Scheme)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.Username)


## Shared Methods
* [IsAvailable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL.IsAvailable)
