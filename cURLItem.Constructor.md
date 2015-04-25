# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Constructor

##Method Signatures
```vbnet
 Sub Constructor(GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
 Sub Constructor(CopyOpts As libcURL.cURLItem) 
```

##Notes
Creates a new instance of a cURLItem. Passing a cURLItem to the constructor will [clone the passed instance](http://curl.haxx.se/libcurl/c/curl_easy_duphandle.html).

If libcURL is not available at runtime, a `PlatformNotSupportedException` will be raised.

##See also
* [cURLItem.InitCallbacks](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.InitCallbacks)
* [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances)