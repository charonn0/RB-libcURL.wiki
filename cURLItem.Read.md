#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Read

##Method Signature
```vbnet
 Protected Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

##Notes
Calls [curl_easy_recv](http://curl.haxx.se/libcurl/c/curl_easy_recv.html). Only available after calling `SetOption(libcURL.Opts.CONNECT_ONLY, True)` Once `Perform` returns you may Read from the easy_handle by calling this method.

##See also
* [cURLItem.Write](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Write)