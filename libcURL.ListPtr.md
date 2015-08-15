# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).ListPtr

##Class Declaration
```vbnet
 Public Class ListPtr
 Inherits libcURL.cURLHandle
```

##Notes
This class represents a list of strings that is managed by libcURL. It underpins other data objects that are used with libcURL such as headers, cookies, FTP command sequences, and more. Use the [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Append) method to add a string to the list.

Once the list is constructed you can pass it to the [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method.

e.g. this sets some HTTP headers for a EasyHandle:
```vbnet
Dim headers As New libcURL.ListPtr
Call headers.Append("X-Hello: World")
Call headers.Append("X-Goodbye: Cruel World")
Dim curlget As New EasyHandle
Call curlget.SetOption(libcURL.Opts.HTTPHEADER, headers)
Call curlget.Perform("http://www.example.com/", 5)
```

You **must** maintain a reference to a `ListPtr` object for the entire duration of all associated transfers. If the object is destroyed then the underlying memory allocated by libcURL will also be freed; doing this while libcURL is still using it will lead to failure.

##Methods
* [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Append)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Count)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Destructor)
* [Free](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Free)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Handle)
* [Item](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Item)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Convert)

##See also
* [`curl_slist_append`](http://curl.haxx.se/libcurl/c/curl_slist_append.html) in the libcURL documentation.