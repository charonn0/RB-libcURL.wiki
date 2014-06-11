# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Headers

##Class Declaration
```vbnet
 Class libcURL.Headers
 Inherits libcURL.curl_slist
```

##Notes
This class represents a linked list of HTTP headers that are managed by libcURL.
Use the [AddHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers.AddHeader) method to add a header to the list.

Once the headers are constructed you can pass it to the [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method using `libcURL.Opts.HTTPHEADER` as the option number.

e.g.
```vbnet
Dim curlget As New cURLItem
Dim h As New libcURL.Headers
Call h.AddHeader("X-Hello", "World")
Call h.AddHeader("X-Goodbye", "Cruel World")
Call curlget.SetOption(libcURL.Opts.HTTPHEADER, h)
Call curlget.Perform("http://www.google.com/", 5)
```

##Methods
* [AddHeader](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Headers.AddHeader)

##See also
* [libcURL.curl_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist)