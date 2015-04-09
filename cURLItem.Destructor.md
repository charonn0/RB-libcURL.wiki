#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Destructor

##Method Signature
```vbnet 
 Protected Sub Destructor()
```

##Notes
Calls [cURLItem.Close](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Close). If there are no other instances then [curl_global_cleanup](http://curl.haxx.se/libcurl/c/curl_global_cleanup.html) is called as well.

##See also
* [cURLItem.Instances](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Instances)