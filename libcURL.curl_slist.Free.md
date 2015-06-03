#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[curl_slist](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist).Free

##Method Signature
```vbnet
 Sub Free()
```

##Notes
Frees the list. Once the list has been freed it can no longer be used. To begin a new list, call the [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist.Append) method. 

You MUST NOT free a list while it is still in use by any [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem). A list is considered "in use" by a cURLItem once it is passed to [cURLItem.SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) with any option number. It will remain "in use" until the same option number(s) for the same cURLItem(s) is set to `Nil`.