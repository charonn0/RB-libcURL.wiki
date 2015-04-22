# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).cURLShare

##Class Declaration
```vbnet 
 Protected Class libcURL.cURLShare
 Inherits libcURL.cURLMulti
```

##Notes
This class implements the [curl_share API](http://curl.haxx.se/libcurl/c/libcurl-share.html). It subclasses  the [cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti) class and uses identical syntax. All [cURLItems](https://github.com/charonn0/RB-libcURL/wiki/cURLItem) that are added to the `cURLMulti` instance will be added to the share as well. Removing the `cURLItem` from a `cURLMulti` instance will also remove it from the share.

`cURLItems` that belong to a `cURLShare` instance may share SSL session data, DNS caches, and/or HTTP cookies. By default nothing is shared.

##Methods
* [AddItem](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.AddItem)
* [Close](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.Close)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.Constructor)
* [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.ShareHandle)
* [RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.RemoveItem)
* [SetShareOption](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.SetShareOption)

##See also
* The [cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti) class