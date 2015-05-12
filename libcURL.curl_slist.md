# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).curl_slist

##Class Declaration
```vbnet
 Protected Class libcURL.curl_slist
 Inherits libcURL.cURLHandle
 Implements ErrorHandler
```

##Notes
This class represents a linked list that is managed by libcURL. It underpins other data objects that are used with libcURL such as headers and cookies. Use the [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Append) method to add a string to the list.

Once the list is constructed you can pass it to the [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method.

e.g. this sets some HTTP headers for a cURLItem:
```vbnet
Dim headers As New libcURL.curl_slist
Call headers.Append("X-Hello: World")
Call headers.Append("X-Goodbye: Cruel World")
Dim curlget As New cURLItem
Call curlget.SetOption(libcURL.Opts.HTTPHEADER, headers)
Call curlget.Perform("http://www.example.com/", 5)
```

You **must** maintain a reference to this object for the entire duration of all associated transfers. If the object goes out of scope and is destroyed then the underlying memory allocated by libcURL will be freed; doing this while libcURL is still using it will lead to failure.

##Methods
* [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Append)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.LastError)

##Class Interfaces
* [ErrorHandler](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ErrorHandler)

##See also
* [`curl_slist_append`](http://curl.haxx.se/libcurl/c/curl_slist_append.html) in the libcURL documentation.