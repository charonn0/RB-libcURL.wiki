#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).Write

##Method Signature
```vbnet
 Protected Function Write(Text As String) As Integer
```

##Notes
Calls [curl_easy_send](http://curl.haxx.se/libcurl/c/curl_easy_send.html). Returns the number of bytes actually written. Experimental.

##See also
* [cURLItem.Read](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Read)