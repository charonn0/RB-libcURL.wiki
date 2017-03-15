## Remarks
libcURL supports several proxy [types](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Type), but basic use is the same for all of them. To enable proxying on an instance of EasyHandle or cURLClient, specify the proxy address, port, type, username, etc. to the appropriate instance of [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine) (e.g. [EasyHandle.ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProxyEngine), [cURLClient.Proxy](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLManager.Proxy)).

## Example
This example performs a [synchronous](https://github.com/charonn0/RB-libcURL/wiki/Synchronous-vs.-Asynchronous-methods) HTTP GET request on the calling thread using a SOCKS5 proxy server.

```vbnet
  Dim curl As New cURLClient
  curl.Proxy.Address = "192.168.1.10" ' setting the address enables proxying
  curl.Proxy.Port = 1081 ' default is 1080
  curl.Proxy.Username = "foo" ' optional
  curl.Proxy.Password = "bar" ' optional
  curl.Proxy.Type = libcURL.ProxyType.SOCKS5 

  If curl.Get("http://www.example.com/") Then
    Dim page As String = curl.GetDownloadedData()
  Else
    MsgBox(libcURL.FormatError(curl.LastError))
  End If
```
