# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ShareHandle

##Class Declaration
```vbnet 
 Public Class ShareHandle
 Inherits libcURL.cURLHandle
```

##Remarks
This class wraps the [curl_share API](http://curl.haxx.se/libcurl/c/libcurl-share.html). 

`EasyHandles` that are added to a `ShareHandle` instance may share SSL session data, DNS caches, and/or HTTP cookies. By default nothing is shared. You must enable the share options you want **before** adding any EasyHandles to the share. Doing so after will raise an error (`CURLSHE_IN_USE` (2))

##Methods
* [AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddItem)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveItem)
* [SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.SetOption)

##See also
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 