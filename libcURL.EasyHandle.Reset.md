#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Reset

##Method Signature
```vbnet
 Sub Reset()
```

##Notes
Resets the EasyHandle to a pristine state. All options that were previously set will be cleared and returned to their default values. This includes libcURL's internal caches, connections, etc. 

##See also
* [curl_easy_reset](http://curl.haxx.se/libcurl/c/curl_easy_reset.html) in the libcURL documentation