RB-libcURL provides REALbasic and Xojo [bindings](http://en.wikipedia.org/wiki/Language_binding) for [libcURL](http://curl.haxx.se/libcurl/c/libcurl.html). RB-libcURL is designed and tested on Windows against [curl-7.34.0-devel-mingw32](http://curl.haxx.se/gknw.net/7.34.0/dist-w32/curl-7.34.0-devel-mingw32.zip) and associated security and compression libraries. The minimum supported libcURL version is [7.15.2](https://github.com/charonn0/RB-libcURL/wiki/libcURL.IsAvailable). 

It is strongly recommended that you familiarize yourself with [libcURL](http://curl.haxx.se/libcurl/c/libcurl-tutorial.html), as this implementation closely resembles libcURL's API.

The [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem) class provides an interface to the [`curl_easy`](http://curl.haxx.se/libcurl/c/libcurl-easy.html) API; each instance of `cURLItem` represents a `curl_easy` handle. 

After creating a new instance, you can set various options for the handle by calling the [`cURLItem.SetOption`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method with the desired [cURL option number](http://curl.haxx.se/libcurl/c/curl_easy_setopt.html) and its new value. 

Once all the desired options have been set (e.g. URL, port, cookies, etc.) you are ready to begin the transfer. Calling the [`cURLItem.Perform`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Perform) method will begin a transfer but will not return until the transfer completes (i.e. it's a blocking call.) 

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
To perform one or more transfers in a non-blocking manner use the [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti) class. The `cURLMulti` class provides an interface to the [`curl_multi`](http://curl.haxx.se/libcurl/c/libcurl-multi.html) API; each instance of `cURLMulti` represents a `curl_multi` handle (AKA a "stack"). In addition, `cURLMulti` fully supports RB/Xojo threads.

##Example
This example sends an HTTP `POST` request containing a custom HTTP header field, and a `multipart/form-data` form with two string elements and one file element.
```vbnet
Dim cURL As New libcURL.cURLItem
Dim form As New libcURL.Form
Dim headers As New libcURL.curl_slist
Call headers.Append("X-Custom-Header: CustomValue")
Call form.AddElement("Test1", "TestValue1")
Call form.AddElement("Test2", "TestValue2")
Dim f As FolderItem = GetOpenFolderItem("")
Call form.AddElement("file", f)
Call cURL.SetOption(libcURL.Opts.HTTPPOST, form)
Call cURL.SetOption(libcURL.Opts.HTTPHEADER, headers)
Call cURL.Perform("http://www.example.com/formsubmit.php", 5)
cURL.Close
```