# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ProxyEngine

## Class Declaration
```realbasic
 Protected Class ProxyEngine
```

## Remarks
This class presents an interface to libcURL's proxy management subsystem (the "proxy engine"). Each instance of EasyHandle has its own proxy engine.

Use this class to set the proxy options for subsequent transfers. libcURL supports using SOCKS4, SOCKS5, HTTP proxy, and HTTP tunnel servers.

Generally, you should not create your own instances of this class. Instead use the [ProxyEngine reference](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProxyEngine) belonging to the EasyHandle whose proxy options you want to modify.

Set (at least) the proxy `Address` property to enable proxying; set the `Address` to the empty string (`""`) to disable. Once enabled, all subsequent requests will be sent through the proxy. 

To exclude a specific domain or IP address from proxying call the `ExcludeHost` method. To stop excluding a host call the `IncludeHost` method. To determine whether requests to a particular host will be proxied call the `IsProxied` method.

## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Constructor)
* [ExcludeHost](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.ExcludeHost)
* [GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.GetAuthMethods)
* [IncludeHost](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.IncludeHost)
* [IsProxied](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.IsProxied)
* [SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetAuthMethods)
* [SetHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetHeader)
* [~~SetProxyHeader~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetProxyHeader)

## Properties
* [Address As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Address)
* [CA_List As MemoryBlock](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.CA_List)
* [CA_ListFile As FolderItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.CA_ListFile)
* [HTTPTunnel As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.HTTPTunnel)
* [Password As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Password)
* [Port As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Port)
* [Secure As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Secure)
* [ServiceName As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.ServiceName)
* [Type As libcURL.ProxyType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Type)
* [UnifiedHeaders As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.UnifiedHeaders)
* [Username As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.Username)

## See also
* [EasyHandle.ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.ProxyEngine)
* [cURLSession.Proxy](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.Proxy)
* [Proxy example](https://github.com/charonn0/RB-libcURL/wiki/Proxying-Example)
