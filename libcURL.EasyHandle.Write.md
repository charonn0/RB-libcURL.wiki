#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).Write

##Method Signature
```vbnet
 Protected Function Write(Text As String) As Integer
```

##Remarks
Calls [curl_easy_send](http://curl.haxx.se/libcurl/c/curl_easy_send.html). Returns the number of bytes actually written. Only available after calling `SetOption(libcURL.Opts.CONNECT_ONLY, True)`. Once `Perform` returns you may Write to the easy_handle by calling this method

##See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Read](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Read)