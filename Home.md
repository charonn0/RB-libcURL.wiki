RB-libcURL provides a RB-friendly interface to libcURL. RB-libcURL is designed and tested on Windows against [curl-7.34.0-devel-mingw32](http://curl.haxx.se/gknw.net/7.34.0/dist-w32/curl-7.34.0-devel-mingw32.zip) and associated security and compression libraries. All main features are known to work under Ubuntu 12.04.

The [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem) class provides an interface to a [curl_easy](http://curl.haxx.se/libcurl/c/libcurl-easy.html) handle. After creating a new instance, you can set various options for the instance by calling the [`cURLItem.SetOption`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method with the desired cURL option number and its new value. The new value may be a `String`, `MemoryBlock`, `Ptr`, `Boolean`, `Integer`, [`Form`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form) or [`curl_slist`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist). 

Once all the desired options have been set (e.g. URL, port, cookies, etc.) you are ready to begin the transfer. Calling the [`cURLItem.Perform`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Perform) method will begin a transfer but will not return until the transfer completes (i.e. it's a blocking call.) To perform one or more transfers in a non-blocking manner use the [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti) class to initiate and manage the transfers using cURLItems.

`cURLItem.Perform` accepts an optional string parameter that can be used to set the URL, port, username, etc. automatically as well as an optional timeout period (in seconds.)

For example:
```vbnet
Dim cURL As New libcURL.cURLItem
Call cURL.Perform("http://username:password@www.example.com:8080/example.txt", 5)
```

is equivalent to:
```vbnet
Dim cURL As New libcURL.cURLItem
Call cURL.SetOption(libcURL.Opts.USERNAME, "username")
Call cURL.SetOption(libcURL.Opts.PASSWORD, "password")
Call cURL.SetOption(libcURL.Opts.PORT, 8080)
Call cURL.SetOption(libcURL.Opts.URL, "http://www.example.com/example.txt")
Call cURL.SetOption(libcURL.Opts.TIMEOUT, 5)
Call cURL.Perform()
```



##Example
This example sends a `multipart/form-data` HTTP form request containing a custom HTTP header field, and a form with two string elements and one file element.
```vbnet
Dim s As New cURLItem
Dim frm As New libcURL.Form
Dim h As New libcURL.Headers
Call h.AddHeader("X-Custom-Header", "CustomValue")
Call frm.AddElement("Test1", "TestValue1")
Call frm.AddElement("Test2", "TestValue2")
Dim f As FolderItem = GetOpenFolderItem("")
Call frm.AddElement("file", f)
Call s.SetOption(libcURL.Opts.HTTPPOST, frm)
Call s.SetOption(libcURL.Opts.HTTPHEADER, h)
Call s.Perform("http://www.example.com/formsubmit.php", 5)
s.Close
```