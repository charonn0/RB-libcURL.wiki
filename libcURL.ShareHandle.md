# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ShareHandle

## Class Declaration
```realbasic 
 Protected Class ShareHandle
 Inherits libcURL.cURLHandle
```

## Remarks
This class wraps the [curl_share API](http://curl.haxx.se/libcurl/c/libcurl-share.html). 

`EasyHandles` that are added to a `ShareHandle` instance may share SSL session data, DNS caches, connection pools, and/or HTTP cookies. By default nothing is shared. You must enable the share options you want **before** adding any EasyHandles to the share. Doing so after will raise an error (`CURLSHE_IN_USE` (2))

## Methods
* [~~AddItem~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddItem)
* [AddTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddTransfer)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [HasTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.HasTransfer)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [~~RemoveItem~~](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveItem)
* [RemoveTransfer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveTransfer)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.SetOption)

## Properties
* [ShareConnections As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.ShareConnections)
* [ShareCookies As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.ShareCookies)
* [ShareDNSCache As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.ShareDNSCache)
* [ShareSSL As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.ShareSSL)

## Example
This example creates two instances of EasyHandle and then adds both of them to a ShareHandle that is configured to share cookies only:

```realbasic
  Dim share As New libcURL.ShareHandle
  Dim easy1 As New libcURL.EasyHandle
  Dim easy2 As New libcURL.EasyHandle
  easy1.CookieEngine.Enabled = True
  easy2.CookieEngine.Enabled = True
  
  share.ShareCookies = True ' must enable the share type before adding EasyHandles
  Call share.AddTransfer(easy1)
  Call share.AddTransfer(easy2)
  
  easy1.URL = "www.example.com/file.html"
  easy2.URL = "www.example.com/image.png"
  
  Dim mb1 As New MemoryBlock(0)
  Dim b1 As New BinaryStream(mb1)
  easy1.DownloadStream = b1

  Dim mb2 As New MemoryBlock(0)
  Dim b2 As New BinaryStream(mb2)
  easy2.DownloadStream = b2
  
  Call easy1.Perform()
  Call easy2.Perform()
  b1.Close
  b2.Close
  
  Call share.RemoveTransfer(easy1)
  Call share.RemoveTransfer(easy2)
```

## See also
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 