#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Read

##Method Signature
```vbnet
 Protected Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

##Remarks
Calls [curl_easy_recv](http://curl.haxx.se/libcurl/c/curl_easy_recv.html). Only available after calling `SetOption(libcURL.Opts.CONNECT_ONLY, True)` Once `Perform` returns you may Read from the easy_handle by calling this method.

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Write](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Write)