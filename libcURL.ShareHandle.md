# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ShareHandle

##Class Declaration
```vbnet 
 Protected Class libcURL.ShareHandle
 Inherits libcURL.MultiHandle
```

##Notes
This class implements the [curl_share API](http://curl.haxx.se/libcurl/c/libcurl-share.html). It subclasses  the [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class and uses identical syntax. All [EasyHandles](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle) that are added to the `MultiHandle` instance will be added to the share as well. Removing the `EasyHandle` from a `MultiHandle` instance will also remove it from the share.

`EasyHandles` that belong to a `ShareHandle` instance may share SSL session data, DNS caches, and/or HTTP cookies. By default nothing is shared.

##Methods
* [AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddItem)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.Destructor)
* [SharedHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.SharedHandle)
* [RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveItem)
* [SetShareOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.SetShareOption)

##See also
* The [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle) class