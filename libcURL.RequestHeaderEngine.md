# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).RequestHeaderEngine

## Class Declaration
```realbasic
 Protected Class RequestHeaderEngine
```

## Remarks
This class presents an interface to libcURL's request header management features (the "request header engine"). Each instance of cURLClient has its own request header engine.

Use this class to add, remove, and update custom request headers. Do not use this class to add, remove, or update HTTP cookies for a request; use the [CookieEngine class](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine) instead.

Generally, you should not create your own instances of this class. Instead use the [RequestHeaders reference](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.RequestHeaders) belonging to the cURLClient whose request headers you want to modify.

## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.Constructor)
* [CopyFrom](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.CopyFrom)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.Count)
* [GetHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.GetHeader)
* [HasHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.HasHeader)
* [Name](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.Name)
* [RemoveHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.RemoveHeader)
* [Reset](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.Reset)
* [SetHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.SetHeader)
* [Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.RequestHeaderEngine.Value)

## Syntax example
```realbasic
  Dim curl As New cURLClient
  curl.RequestHeaders.SetHeader("X-Example-Header", "Example Value") ' sets a header
  curl.RequestHeaders.SetHeader("Accept", "text/html") ' overrides the default Accept header
  curl.RequestHeaders.RemoveHeader("X-Example-Header") ' clears a header by name
  curl.RequestHeaders.Reset() ' clears all headers and resets defaults
```

## See also
* [EasyHandle.SetRequestHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetRequestHeader)
