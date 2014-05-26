#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).GetInfo

##Method Signature
```vbnet
 Protected Sub GetInfo(InfoType As Integer, Buffer As Ptr)
```

##Notes
Calls [curl_easy_getinfo](http://curl.haxx.se/libcurl/c/curl_easy_getinfo.html). Pass a MemoryBlock suitable to contain the _InfoType_ requested.

##See also
* [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)