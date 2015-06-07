#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Destructor

##Method Signature
```vbnet 
 Protected Sub Destructor()
```

##Notes
Calls [EasyHandle.Close](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Close). If there are no other instances then [curl_global_cleanup](http://curl.haxx.se/libcurl/c/curl_global_cleanup.html) is called as well.

##See also
* [EasyHandle.Instances](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Instances)