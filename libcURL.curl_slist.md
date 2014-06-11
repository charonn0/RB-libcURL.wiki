# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).curl_slist

##Class Declaration
```vbnet
 Class libcURL.curl_slist
```

##Notes
This class represents a linked list that is managed by libcURL. It underpins other data objects that are used with libcURL such as headers and cookies. Use the [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Append) method to add a string to the list.

Once the list is constructed you can pass it to the [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method.

e.g. this sets some HTTP headers for a cURLItem:
```vbnet
Dim curlget As New cURLItem
Dim h As New libcURL.curl_slist
Call h.Append("X-Hello: World")
Call h.AddHeader("X-Goodbye: Cruel World")
Call curlget.SetOption(libcURL.Opts.HTTPHEADER, h)
Call curlget.Perform("http://www.google.com/", 5)
```

##Methods
* [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Append)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.LastError)

##See also
* [libcURL.Headers](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers)